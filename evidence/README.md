# ChalkOS registry replay

[Commitkin](https://www.commitkin.com) compared the packaged Go module on either side of [ChalkOS PR 504](https://github.com/chalkos-dev/chalkos/pull/504) with the existing registry test in chalkos-k8s. This is an independent historical replay.

| Revision | Upstream | Demo |
| --- | --- | --- |
| Parent | aa8c65df33480640db7389a97dcda8e5e4288486 | deb4b472092c62489f958a3fa2ae5ec204b78666 |
| Squash on main | 5d607e1ba7f0ee971c2ce1d95a5b5112e8bc8eab | 0bf73740cffa40e4d242976fd79f1a2b7971fd25 |
| Consumer at the dependency bump | 68966f1ec59d737de97b46246d0f4b0362729ca5 | b2937e0dd8f83572c6fe0cc7c7df20016637fc39 |

On the PR branch, a16463225d28fbe3c27da36dfddee7b4c94b45c1 changed `Registry.Push` from `v1.Image` to `*ociimage.Manifests` relative to c4c19b8a4d43258064b3303172db15f7cb6541d2. The default-branch squash contains this same change. The [v0.36.0 release](https://github.com/chalkos-dev/chalkos/releases/tag/v0.36.0) on December 12, 2026 includes later commits too. Its `pkg/chalkbuild/registry.go` matches the squash.

Both snapshots omit the upstream .github directories. All 43 producer file changes match the squash diff. In the consumer, we added the generated [workflow](https://github.com/commitkin/demo-chalkos-k8s/blob/b2937e0dd8f83572c6fe0cc7c7df20016637fc39/.github/workflows/commitkin-compatibility.yml) with a pinned Go image and a setup step to print the selected package. We ran `go mod download all` once to complete go.sum for offline use, adding 279 checksums and retaining every original entry. The consumer go.mod and all Go source files stayed byte-identical to [the bump](https://github.com/chalkos-dev/chalkos-k8s/pull/109). The [original CI job](https://github.com/chalkos-dev/chalkos-k8s/actions/runs/49033264045/job/150822027010) reported the mismatch during go vet. Our go test replay failed compiling the test at the same source location. No candidate registry request ran.

## Reproduction

- Use Linux amd64 with `golang:1.27.5-bookworm@sha256:d4287285014a0f2664e06158c254c19ac707abbdc2120e66cf6a5b6b6d29ed8f`. Use the demo revisions above and run `go test -run ^TestOSImageThroughTheClusterRegistry$ ./pkg/registry` through Commitkin. Only one test is selected. Its registry runs locally.
- The runner packages each producer using the Go module ZIP rules. Go still reports the consumer's v0.36.0 requirement in both cases. A temporary replace directive selects the extracted ZIP at /tmp/commitkin-go-target. The setup logs show Go’s selected chalkbuild directory, the registry.go hash and the Push signature. Commitkin checks the extracted files against the ZIP and compares the other modules' versions and checksums. The ZIP's internal v0.0.0 directory is a packaging placeholder.
- For the local replay we used the [Go adapter](https://github.com/commitkin/commitkin/tree/fe468cf4da5b8876f616e85f15ba2cfb57f26366/runner/assets/gosuite) with its module files prepared as in installGoSuite. Fresh network-disabled containers reused the downloaded modules and Go build cache. The adapter forces `-count=1`, checks JSON events and confirms compiler diagnostics with vet disabled.
- For the separate local control, apply [only the test fix](https://github.com/chalkos-dev/chalkos-k8s/commit/5d9d6b736d739842a376422f85b19d9bd1cbf8d5) to the demo consumer and rerun with the same candidate ZIP. The patch replaces the direct image assignment with `ociimage.NewManifests` and checks its error. The test's Push call and assertions are unchanged. The verbose cross-check prints the module count (335 including the main module and ChalkOS) and the test name.
