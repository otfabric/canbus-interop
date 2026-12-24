# Changelog

Release notes with details: [RELEASE.md](RELEASE.md).

## v0.8.0

Contract 1.4 unchanged. cantools 46.0.0, python-can 4.7.0 (its TRC, ASC and
candump formats keep more of a frame: `fixtures/logs` regenerated), current
base images; `make selftest-<suite>` runs again.

## v0.7.1

Contract 1.4 unchanged. The Python images install only hash-pinned wheels
(`--require-hashes`); versions.yaml records `wheel_sha256` or
`source_sha256` for every implementation and the tools (jsonschema 4.26.0,
virtme-ng 1.42, shellcheck v0.11.0), and `scripts/check-versions.sh` checks
them and the base images of `own/*/Dockerfile`. Licence texts also under
`/licenses/<component>/` in every image. The Own stack workflow pulls the
references by the digests of `manifest.json`.

## v0.7.0

Contract 1.4: `independentEngine` in the version document. OT Fabric's own
go-canbus image (`own/go-canbus`, adapter `otfabric`, not in a release) with
the manual Own stack workflow; `scripts/lib.sh` and `scripts/interop.sh`
(`make interop`); the `dbc` suite checks further codecs against both oracles.

## v0.5.0

Contract 1.3: CAN XL. Frame documents with `"xl": true`, `--xl` on send,
receive and capture, capability `xl` (canutils: can-utils v2025.01 cansend
and candump, Linux ≥ 6.9); fixture `fixtures/frames/xl.jsonl`; self-test
suite `xl`. The canutils receiver counts only the frames it accepts (CAN FD
or CAN XL frames without `--fd`/`--xl` no longer use up `--count`).

## v0.4.0

ARXML fixture `multiplexed.arxml` (MULTIPLEXED-I-PDUs with static and
dynamic parts, Intel and Motorola selectors) with decode and encode
vectors; the self-test checks cantools against hand-worked probe frames
(canmatrix 1.3.3 cannot read multiplexed PDUs). Contract 1.2 unchanged.

## v0.3.0

Contract 1.2: slcan interfaces for pythoncan (`send`/`receive` with
`--interface slcan:<pyserial URL>`, python-can's slcan interface over
pyserial 3.5), capability `slcan`, self-test suite `slcan`.

## v0.2.0

Contract 1.1: `log-convert` (python-can's ASC, BLF, TRC, CSV and candump
readers and writers) and AUTOSAR ARXML for cantools and canmatrix, with
log and ARXML fixtures; cantools 45.1.1; weekly upstream pin check;
self-test suites for ARXML and logs; ISO-TP self-test runnable without
Docker (chroot) and in a microVM.

## v0.1.0

First release: container contract 1.0, JSON Schemas, seven reference images
(can-utils incl. kernel ISO-TP, python-can, socketcan-rs, Scapy,
python-can-isotp, cantools, canmatrix), frame/DBC/KCD fixtures,
capability-driven self-test (raw CAN, ISO-TP, DBC), CI on amd64 and arm64
with vcan, tag-driven multi-arch release to GHCR.
