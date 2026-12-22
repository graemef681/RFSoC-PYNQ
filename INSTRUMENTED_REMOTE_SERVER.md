# Instrumented PYNQ.remote server: build and Classic PYNQ package

This note is for the RFSoC-PYNQ 4.0/AMD 2025.2 tree and the RFSoC4x2.

`RFSoC-PYNQ/pynq` is the PYNQ Git submodule and targets the
`graemef681/PYNQ` fork. Keep the instrumentation implementation on a dedicated
branch in that fork. RFSoC-PYNQ consumes it by recording the exact submodule
commit. The parent repository does not record a floating branch, so both the
PYNQ commit and the RFSoC-PYNQ commit that pins it must be retained with the
results. Never implement the change in a generated BitBake work directory.

The purpose is to answer the paper reviewers with measured boundaries for the
PYNQ-HelloWorld overlay, MMIO, DMA and buffer-streaming operations. The existing
client tests already measure the complete client-observed calls. This server
build must expose the time spent after a request reaches the server.

## 1. Source locations

From the RFSoC-PYNQ checkout:

```text
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/pynq-cpp.bb
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/cpp/pynq-remote.cc
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/cpp/mmio.cc
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/cpp/buffer.cc
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/cpp/device.cc
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/protos/
pynq/sdbuild/boot/meta-pynq/recipes-apps/pynq-cpp/files/pynq-remote.service
```

Make the changes in the `pynq` submodule on an instrumentation branch in the
PYNQ fork, and commit them before building:

```bash
cd pynq
git remote -v
git switch -c instrument-remote-server
# edit, build and test
git add <instrumented-source-files>
git commit
git push -u origin instrument-remote-server
```

Verify that `origin` is the `graemef681/PYNQ` fork before pushing. If the branch
already exists, fetch it and use `git switch instrument-remote-server` rather
than creating it again.

After pushing the PYNQ commit, return to RFSoC-PYNQ and record the submodule
revision on an RFSoC-PYNQ instrumentation/build branch:

```bash
cd ..
git switch -c instrument-remote-server
git status --short
git add pynq
git commit -m "Use instrumented PYNQ.remote server"
git push -u origin instrument-remote-server
```

`git diff --submodule=log` should show the intended PYNQ commit transition.
Anyone reproducing the build then checks out the RFSoC-PYNQ commit and runs:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

This checks out the exact instrumented PYNQ commit even if the branch later
moves. The server binary/package manifest should contain both commit hashes.

## 2. Instrumentation boundary

### First implementation constraint

Keep the first implementation in `cpp/pynq-remote.cc`. This file contains the
gRPC service handlers and can time immediately around their calls into the
existing MMIO, buffer, device and XRT-facing classes. Do not change the public
PYNQ C++ APIs, the client API, or the protobuf definitions for this version.

Compile the code only when a CMake option is enabled:

```cmake
option(PYNQ_REMOTE_INSTRUMENTATION "Build server-side timing instrumentation" OFF)
if(PYNQ_REMOTE_INSTRUMENTATION)
    target_compile_definitions(pynq-remote PRIVATE PYNQ_REMOTE_INSTRUMENTATION=1)
endif()
```

The exact placement must follow the existing `pynq-remote` target definition.
Add a matching BitBake `PACKAGECONFIG` or `EXTRA_OECMAKE` setting which supplies
`-DPYNQ_REMOTE_INSTRUMENTATION=ON` for the instrumented build. Do not make the
instrumented build the recipe default. This produces a normal server with the
code compiled out and a deliberate instrumented variant from the same source.

Put the trace helpers in a small block in `pynq-remote.cc` under:

```cpp
#ifdef PYNQ_REMOTE_INSTRUMENTATION
// trace clock, request counter, JSONL writer and scoped timing helpers
#endif
```

Handler entry/exit, protobuf byte sizes, stream message/byte counts, time spent
in gRPC stream `Read`/`Write`, and time immediately around calls into the
existing backend objects are all observable here. This provides the relevant
application breakdown without instrumenting the PYNQ C++ API itself. It cannot
split the internal stages of a single backend/XRT method; add that deeper
instrumentation only if the first results show that one such method is a large,
unexplained component.

Use `std::chrono::steady_clock` for durations. Do not use wall-clock time to
calculate a duration. Give every RPC a server-local monotonically increasing
`request_id`, and write one compact JSON object per completed RPC. At minimum:

```json
{"schema":"pynq-remote-trace-v1","request_id":42,"rpc":"Mmio/read","start_ns":123,"handler_ns":8100,"backend_ns":900,"request_bytes":28,"response_bytes":4,"stream_messages":0,"payload_bytes":0,"status":"OK"}
```

Record these fields:

| Field | Meaning |
|---|---|
| `schema` | Fixed trace schema version |
| `server_build` | Git commit or build identifier |
| `request_id` | Server-local unique ID |
| `rpc` | Service and method name |
| `start_ns`, `end_ns` | `steady_clock` timestamps in the server process |
| `handler_ns` | Whole handler duration |
| `backend_ns` | Time immediately around the C++/XRT/MMIO/backend operation |
| `request_bytes`, `response_bytes` | Protobuf `ByteSizeLong()` values where available |
| `stream_messages` | Number of messages read or written by a streaming RPC |
| `payload_bytes` | Application payload bytes across the stream |
| `status` | gRPC completion status |

For streaming buffer calls, also record time in `reader->Read()` or
`writer->Write()` separately from buffer copy/XRT work. These calls include
gRPC flow control and transport waiting, so label them `grpc_read_ns` and
`grpc_write_ns`; do not call them pure network time.

Instrument the operations used by PYNQ-HelloWorld first:

- `MMIOImpl`: `get_mmio`, `read`, `write`, `release_mmio`;
- `BufferImpl`: `allocate`, streaming `write`, streaming `read`, `flush`,
  `invalidate`, `physical_address`, `freebuffer`;
- `RemoteDeviceImpl`: bitstream attributes, streaming bitstream `download`,
  and the actual device-programming/backend call;
- any cleanup performed when a new overlay/session starts.

Inside each handler, time the whole handler and separately wrap the narrowest
backend call. For example, an MMIO read should distinguish map lookup and
handler logic from `mmio->read(...)`. A streamed buffer write should distinguish
time blocked reading gRPC messages, bytes copied into the mapped buffer, and the
flush/XRT synchronization. Do the equivalent split for output reads and
invalidation.

Within an instrumentation-enabled binary, keep trace collection runtime-selectable,
for example:

```text
PYNQ_REMOTE_TRACE=1
PYNQ_REMOTE_TRACE_FILE=/var/log/pynq-remote/trace.jsonl
```

With compile-time instrumentation disabled, all tracing code should disappear.
With it compiled in but runtime tracing disabled, the hot path should be one
predictable branch. Write
complete JSON records under a mutex, or enqueue them to one logging thread, so
records from concurrent RPC handlers cannot interleave. Do not flush the file
after every record during performance runs. Flush at a controlled end point or
on `SIGTERM`.

The initial version should not modify the `.proto` files. Returning timing data
in responses would require synchronized client/protocol changes. Use the gRPC
metadata call ID described below for exact client/server correlation and keep
the timing results in client and server JSONL records.

## 3. Correlating Python operations with server RPCs

Correlation by timestamp or RPC order is not sufficient. The existing
PYNQ-HelloWorld output has two separate views:

- `frames.csv` records Python-side stages such as `dimension_config_ms`,
  `send_transfer_ms`, `completion_check_ms` and `recv_wait_ms`;
- `rpcs.csv` groups a separately traced warmed frame by RPC method.

For example, the current RFSoC4x2 remote trace contains 43 calls: 22 MMIO
reads, 11 MMIO writes, six physical-address queries, one buffer write, one
flush, one invalidate and one buffer read. Because those rows are aggregated,
they cannot prove which individual MMIO access belongs to a particular Python
line. The instrumented campaign must retain one row per call.

### Correlation identifiers

The benchmark-side stub wrapper should attach ordinary gRPC request metadata:

```text
x-pynq-run-id: 20261222T120000Z_RFSoC4x2_remote
x-pynq-operation-id: frame-0007
x-pynq-stage: send-transfer
x-pynq-rpc-sequence: 000012
x-pynq-client-call-id: <run-id>:frame-0007:send-transfer:000012
```

The client writes these fields with the RPC method, client start/end time,
protobuf byte estimates and source-stage label. In `pynq-remote.cc`, obtain the
same values from `ServerContext::client_metadata()` and include them in the
server JSONL record. `x-pynq-client-call-id` is the exact database join key.

This does not require a `.proto` change or a public PYNQ API change. Python gRPC
callables already accept a `metadata=` argument. Extend the test repository's
existing generated-stub wrapper (`_profile_stub_calls`) to append the metadata
when it calls the original stub. Wrap all stubs in `RemoteDevice._stub` for the
instrumented tests, including `device`, `mmio` and `buffer`, rather than only
the two stubs currently used by the one-frame profile.

The production PYNQ.remote client can remain unchanged. This is benchmark
instrumentation around its generated gRPC stubs. Do not edit generated
`*_pb2_grpc.py` files.

### Assigning the Python operation and stage

Each measured top-level operation receives an ID before it starts:

- overlay load: `overlay-0000`, `overlay-0001`, ...;
- MMIO sample: `mmio-read-000123` or `mmio-write-000123`;
- polling repetition and read: `poll-003-read-042`;
- resizer frame: `frame-0007`.

The application benchmark sets a stage label around the Python expression being
measured. The generated-stub wrapper reads the active labels and assigns the
next sequence number. The resizer stages should be:

| Python operation | Stage label | Typical remote calls |
|---|---|---|
| `r.read(0x00)` accelerator check | `accelerator-check` | MMIO read |
| four dimension assignments | `dimension-config` | MMIO writes and possibly reads from register handling |
| `recvchannel.transfer(output)` | `recv-transfer` | buffer address query plus DMA MMIO reads/writes |
| `sendchannel.transfer(input)` | `send-transfer` | input buffer write/flush, address query and DMA MMIO |
| `r.write(0x00, 0x01)` | `accelerator-start` | MMIO write |
| `_completed()` | `completion-check-N` | DMA status MMIO reads and accelerator status read |
| `sendchannel.wait()` | `send-wait` | DMA status MMIO reads |
| `recvchannel.wait()` | `recv-wait` | DMA status, output invalidate and streamed buffer read |
| host NumPy copy | `output-copy` | no RPC expected |

One Python line may deliberately produce multiple RPCs. The goal is therefore
not a one-line/one-RPC assumption: all RPCs carry the stage of the Python
operation that caused them.

`FixedFrameResizer` runs blocking operations in a one-worker executor. If
stage labels are stored with `contextvars`, explicitly propagate them into the
executor using `contextvars.copy_context().run`; asyncio does not automatically
propagate a context into `run_in_executor`. An equally valid initial
implementation is an explicit trace context passed to that single worker. Do
not use an unprotected process-global current-stage variable if concurrent
operations may later be tested.

### Overlay-download correlation

The current remote client does not necessarily use the server's `download` RPC.
Its `RemoteDevice.download()` currently performs several file RPCs: it sets
bitstream attributes, checks/uploads the converted bitstream under
`/lib/firmware`, writes FPGA-manager flags, and writes the firmware name to
`/sys/class/fpga_manager/fpga0/firmware`. That last sysfs write triggers FPGA
programming. Instrument the methods that this implementation actually calls:

- cleanup and state/flags file reads;
- `set_bitstream_attrs`;
- `existsfile` for the remote bitstream;
- streamed `writefile` upload, separated into gRPC read and file-write time;
- `writefile` of FPGA-manager flags;
- `writefile` of the firmware sysfs attribute, including the blocking kernel
  write/close that programs the PL;
- subsequent AXI-width and post-download MMIO/file operations.

The client tracer can classify these using RPC method, file path and sequence,
without modifying `RemoteDevice.download()`. Keep the existing client phases
(`metadata_parse`, `host_setup`, `device_download`, `post_download`) and add
per-RPC rows underneath `device_download`. This directly supports the reviewer
breakdown while preserving the normal `Overlay(path)` call.

Each overlay trial starts a fresh Python process. Generate its run/operation ID
in the parent benchmark and pass it to the child through an environment
variable or argument so the server trace and `overlay_runs.csv` retain the same
identifier.

### MMIO and polling correlation

For `run_mmio_benchmark.py`, assign one operation ID to every timed
`control.read()` or `control.write()`. The resulting join is direct:

```text
mmio_samples.csv.client_call_id
    = client_rpcs.jsonl.client_call_id
    = server_trace.jsonl.client_call_id
```

For polling, retain both the repetition and read index. This makes it possible
to plot individual read latency, server MMIO time, non-backend server time and
client-observed residual, rather than only reads per second.

### Joined timing budget

For a synchronous unary RPC:

```text
client_rpc_total
  = server_handler
  + client/gRPC/transport residual

server_handler
  = measured backend call
  + measured server non-backend work
```

Calculate:

```text
server_non_backend = server_handler - server_backend
client_grpc_transport_residual = client_rpc_total - server_handler
python_local_or_unattributed = python_operation_wall - union(client RPC intervals)
```

The residual includes client protobuf work, client gRPC, network transit,
server scheduling before handler entry, response transport and client response
decoding. It must not be labelled pure serialization or pure network time.
For streaming calls, also report server `grpc_read_ns`, `grpc_write_ns`, buffer
copy/file I/O/backend time, message count and payload bytes.

The host and board clocks do not need to be synchronized to join records or
compare durations because the opaque call ID supplies correlation and each
duration is calculated on one machine. Clock synchronization is required only
to draw a single absolute cross-machine event timeline.

### Serialization and network labels

Do not infer serialization or network time merely by subtracting the server
handler from the client RPC duration. Use the following measurement levels.

#### Client protobuf serialization

The generated Python stubs supply explicit callbacks when each method is
created:

```python
request_serializer=ReadRequest.SerializeToString
response_deserializer=ReadResponse.FromString
```

A benchmark channel proxy can wrap these callbacks with `perf_counter_ns()`
before the normal stubs are constructed. This measures the actual client
protobuf encode and decode callbacks and can write:

```text
client_request_serialize_us
client_response_deserialize_us
```

Do not edit generated `*_pb2_grpc.py` files. Implement the wrapper around the
channel's `unary_unary`, `stream_unary`, `unary_stream` and, if required,
`stream_stream` constructors. Streaming calls need a per-message sequence and
the sum and distribution of codec time, not just one duration.

The current experiments issue one synchronous operation at a time. Associate
codec callbacks with the active `client_call_id`; if concurrency is introduced,
use a concurrency-safe per-call context/queue and test correlation explicitly.

#### Server protobuf serialization

The synchronous C++ handler starts after the request has been deserialized and
normally returns before the response has been serialized. Timing only
`pynq-remote.cc` therefore cannot measure the actual server protobuf codec.
A gRPC server interceptor can add useful receive/send hook timestamps, but those
hooks must be named for what they observe; they are not automatically pure
codec durations.

Exact server request-deserialization and response-serialization time requires
instrumenting the generated C++ service/serialization path or the matching
gRPC/protobuf runtime build. That is a second build tier and means packaging the
matching instrumented gRPC libraries with the server. Do not time an extra
`SerializeToString()` in the handler and present it as the real RPC codec time;
that is only a serialization microbenchmark and adds work not present in the
normal path.

#### Network time

Application timestamps alone cannot isolate pure network transit. The interval
between client call and server handler also contains client gRPC work, kernel
socket work, server scheduling, HTTP/2 processing and request deserialization.

Use two distinct metrics:

1. `rpc_transport_queue_residual_us`: the per-RPC residual after subtracting
   measured client codec and server handler components. This is always
   available but must retain the combined label.
2. `network_transit_us`: only populate this when it comes from synchronized
   transport/packet timestamps.

For actual network transit, capture the unencrypted gRPC connection at both the
host and board and synchronize their clocks with PTP where supported. Record
clock offset and uncertainty with every campaign. Hardware timestamping is
preferred; software PTP/timestamps may be adequate for millisecond netem
conditions but can be too uncertain for the sub-millisecond direct link. Use
the call metadata/HTTP/2 stream association to relate traffic to an RPC. TCP
segmentation, retransmission and HTTP/2 multiplexing mean a large streaming RPC
has multiple packet transit samples rather than one simple duration.

If sufficiently accurate synchronization is unavailable, report independent
network measurements such as ICMP RTT, packet loss and throughput alongside
`rpc_transport_queue_residual_us`. Do not rename ICMP RTT as the network portion
of a particular RPC.

The recommended first instrumented build therefore reports exact client codec,
server handler/backend, stream and total RPC measurements, plus the combined
transport/queue residual. Add dual-ended packet capture for campaigns where a
defensible separate network label is required. Modify the gRPC runtime only if
the reviewers require exact server codec time rather than measured client codec
time and a server-side residual.

Store the joined output as `rpc_breakdown.csv` with at least:

```text
run_id, operation_id, stage, client_call_id, rpc_sequence, rpc,
client_total_us, server_handler_us, server_backend_us,
server_non_backend_us, client_grpc_transport_residual_us,
client_request_serialize_us, client_response_deserialize_us,
rpc_transport_queue_residual_us, network_transit_us,
request_bytes, response_bytes, payload_bytes, stream_messages, status
```

Keep the raw client and server JSONL files. The CSV is derived analysis data and
must be reproducible from those raw records.

## 4. Measurement cautions

Server instrumentation can measure handler and backend durations, but it cannot
by itself isolate all protobuf serialization or one-way network delay:

- server request deserialization happens before the synchronous handler;
- response serialization may happen after the handler returns;
- `Read`/`Write` on a stream contains transport, flow-control and codec work;
- clocks on the host and board are not directly subtractable unless they are
  synchronized and the synchronization uncertainty is reported.

Use the host client timing, server trace, ICMP/network condition data and, when
needed, packet capture together. Report residual time as client/gRPC/transport
overhead, not as serialization alone. A later gRPC interceptor or patched gRPC
codec is required to isolate serialization precisely.

Measure the instrumentation effect. Run at least 30 frames for each condition:

1. uninstrumented server;
2. instrumented binary with tracing disabled;
3. instrumented binary with tracing enabled.

Record the PYNQ commit, RFSoC-PYNQ commit, server SHA-256, trace schema, board,
image version, client commit and network condition with every result.

## 5. Build the server with EDF/BitBake

Use the Docker and 2025.2 setup documented by `pynq/sdbuild/README.md`. From the
top of RFSoC-PYNQ, build the existing container if needed:

```bash
cd pynq/sdbuild
docker build \
  --build-arg USERNAME="$(whoami)" \
  --build-arg USER_UID="$(id -u)" \
  --build-arg USER_GID="$(id -g)" \
  -t pynqdock:latest .
cd ../..
```

Set the tool and licence locations for this host. The 2025.2 tools are on the
moved HDD at the path below. Replace the licence path with a real licence file
or directory before building; the current host's `~/.Xilinx` directory contains
no `.lic` file:

```bash
export XILINX_TOOLS=/data/tools/Xilinx/2025.2
export XILINXD_LICENSE_FILE=/path/to/licence.lic
```

If using a `port@server` licence instead of a file, pass the variable with
`-e XILINXD_LICENSE_FILE` but omit the licence `-v` mount in the command below.

The normal RFSoC4x2 remote-image target rebuilds the `pynq-cpp` recipe from the
checked-out sources and produces a useful integration image:

```bash
docker run --init --rm --network host \
  -e XILINX_TOOLS -e XILINXD_LICENSE_FILE \
  -v "$XILINX_TOOLS:$XILINX_TOOLS:ro" \
  -v "$XILINXD_LICENSE_FILE:$XILINXD_LICENSE_FILE" \
  -v "$PWD:/workspace" --privileged pynqdock:latest \
  bash -lc 'cd /workspace/pynq/sdbuild && make BOARDDIR=/workspace/boards BOARDS=RFSoC4x2 pynqremote_RFSoC4x2'
```

`BOARDDIR=/workspace/boards` is necessary because RFSoC4x2 is defined in the
RFSoC-PYNQ parent repository, outside the PYNQ submodule's `boards/` directory.
Keep the checkout mounted at `/workspace`: the existing EDF cache's
`local.conf` refers to `/workspace/pynq/sdbuild/edf-cache`.

`build_edf_remote_rootfs.sh` runs `cleansstate` for `pynq-cpp`, so edits should
not be hidden by an old sstate object. The full image is expected at:

```text
pynq/sdbuild/output/RFSoC4x2-4.0.0-remote.img
```

To iterate on only the recipe after the EDF workspace has been initialized,
enter the same container, source the EDF environment, and build the package:

```bash
cd /workspace/pynq/sdbuild/edf-cache/pynq-edf
source edf-init-build-env
MACHINE=rfsoc4x2 bitbake -c cleansstate pynq-cpp
MACHINE=rfsoc4x2 bitbake pynq-cpp
MACHINE=rfsoc4x2 bitbake -c deploy pynq-cpp
```

Confirm the actual machine name from `boards/RFSoC4x2/edf.env`; use its
`EDF_LINUX_MACHINE` value if it differs from `rfsoc4x2`. Do not package an
arbitrary file from a BitBake work directory. Take the deployed binary or RPM
from the active build's `tmp/deploy/` tree and record its hash.

## 6. Prepare a Classic-PYNQ installation bundle

Classic PYNQ 4.0 is Ubuntu-based, while the remote image is assembled by
BitBake. Do not try to install an RPM directly into Classic PYNQ. Make a tarball
with an explicit installer and an isolated library directory.

The bundle should have this layout:

```text
pynq-remote-instrumented-RFSoC4x2/
  bin/pynq-remote
  lib/                         # only required libraries absent/incompatible on Classic
  systemd/pynq-remote-instrumented.service
  install.sh
  uninstall.sh
  manifest.txt
  SHA256SUMS
  SOURCE_COMMIT
```

Use the BitBake recipe/package data as the dependency source of truth. On the
build side inspect the binary with the AArch64 sysroot tools (`readelf -d` and
the recipe dependency graph). On the board compare with `ldd`. Bundle gRPC,
protobuf and other libraries that Classic PYNQ does not provide in compatible
versions. Do not replace the board's glibc, loader, XRT, zocl or system C++
libraries globally. Prefer the Classic image's matching XRT and expose private
libraries only to this service with:

```ini
Environment=LD_LIBRARY_PATH=/opt/pynq-remote-instrumented/lib:/opt/xilinx/xrt/lib
```

The service should use a distinct name, preserve the normal runtime setup, and
write traces to a known directory:

```ini
[Unit]
Description=Instrumented PYNQ.remote server
After=network.target

[Service]
Type=simple
User=root
Environment=PYNQ_REMOTE_TRACE=1
Environment=PYNQ_REMOTE_TRACE_FILE=/var/log/pynq-remote/trace.jsonl
Environment=LD_LIBRARY_PATH=/opt/pynq-remote-instrumented/lib:/opt/xilinx/xrt/lib
ExecStart=/opt/pynq-remote-instrumented/bin/pynq-remote
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
```

The installer should:

1. require root and AArch64;
2. stop and disable any existing `pynq-remote` service;
3. install only under `/opt/pynq-remote-instrumented`;
4. create `/var/log/pynq-remote` with root ownership;
5. install the distinct systemd unit, run `systemctl daemon-reload`, but ask for
   an explicit enable/start action;
6. save a manifest and hashes so the install is reversible.

The uninstaller should stop/disable only the instrumented unit and remove only
files listed by the bundle. It must not remove Classic PYNQ or XRT files.

Before copying the bundle, test its dynamic linkage in an RFSoC4x2 Classic PYNQ
4.0 environment. A successful `ldd` with no `not found` entries is necessary but
not sufficient; run the server, check its port and journal, then run an overlay
download, MMIO read/write, buffer allocation and a 30-frame resizer test.

Create the final archive and checksums on the build host:

```bash
tar -C package-root -czf pynq-remote-instrumented-RFSoC4x2.tar.gz \
  pynq-remote-instrumented-RFSoC4x2
sha256sum pynq-remote-instrumented-RFSoC4x2.tar.gz \
  > pynq-remote-instrumented-RFSoC4x2.tar.gz.sha256
```

## 7. Install and operate alongside Classic PYNQ

Copy the archive to the board, verify it, extract it, and run its installer:

```bash
scp pynq-remote-instrumented-RFSoC4x2.tar.gz* xilinx@BOARD_IP:/home/xilinx/
ssh xilinx@BOARD_IP
cd /home/xilinx
sha256sum -c pynq-remote-instrumented-RFSoC4x2.tar.gz.sha256
tar -xzf pynq-remote-instrumented-RFSoC4x2.tar.gz
cd pynq-remote-instrumented-RFSoC4x2
sudo ./install.sh
sudo systemctl enable --now pynq-remote-instrumented
sudo journalctl -u pynq-remote-instrumented -f
```

Classic PYNQ and PYNQ.remote must not control the FPGA concurrently. For a
Classic test:

```bash
sudo systemctl stop pynq-remote-instrumented
```

Restart the Python/Jupyter kernel before each overlay-download trial. For a
remote test, stop any Classic notebook/kernel that owns the device, start the
service, clear or rotate the trace, then run the host test:

```bash
sudo systemctl start pynq-remote-instrumented
sudo systemctl status pynq-remote-instrumented --no-pager
```

After each campaign, copy `trace.jsonl` into that campaign's result directory
and add the server hash and commit to its metadata. Never silently combine
traces from separate runs.

## 8. Acceptance checklist

- Instrumented server builds from a clean committed PYNQ revision.
- Full RFSoC4x2 PYNQ.remote image boots and passes a basic remote test.
- Standalone archive installs on a fresh RFSoC4x2 Classic PYNQ 4.0 image.
- Installation does not overwrite Classic PYNQ, XRT or system libraries.
- Classic mode works when the remote service is stopped.
- Remote mode passes overlay, MMIO and at least 30 resizer frames.
- JSONL contains one valid record per tested RPC with byte and timing fields.
- Uninstrumented, tracing-off and tracing-on overhead is measured.
- Client result and server trace retain commits, hashes and network condition.
- The package uninstalls cleanly and the board returns to Classic-only use.

The resulting measurements should be described as a decomposition of
client-observed time into measured client stages, measured server handler and
backend stages, and a residual gRPC/transport component. Do not label the
residual as pure network or serialization time without the extra codec/packet
instrumentation needed to prove that boundary.
