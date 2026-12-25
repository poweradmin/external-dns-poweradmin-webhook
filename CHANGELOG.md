# Changelog

## [2.0.8](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.7...v2.0.8) (2026-12-25)


### Dependency Updates

* update indirect Go modules ([#239](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/239)) ([5a80f45](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/5a80f4580e9134e7e708f2e066d4571784726cba))

## [2.0.7](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.6...v2.0.7) (2026-12-24)


### Bug Fixes

* **deps:** update Go to 1.27.5 for security fixes ([#233](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/233)) ([c101814](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/c10181472cda439a965335b01f688d8ef29aa6c0))


### Dependency Updates

* bump the go-modules group across 1 directory with 30 updates ([#232](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/232)) ([5f29a7a](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/5f29a7a9133e9a13bc900def3cefdebe4c0bc2ee))

## [2.0.6](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.5...v2.0.6) (2026-12-06)


### Dependency Updates

* bump distroless/static-debian13 from `aafe993` to `8ce6dd8` ([#222](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/222)) ([85a66eb](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/85a66eba486c005fda7d59e9a85947989302d92a))
* bump the go-modules group with 16 updates ([#226](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/226)) ([243366a](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/243366a53452fd8851e604a2a8b3fadf29d83cfd))
* bump the go-modules group with 4 updates ([#223](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/223)) ([43f4c63](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/43f4c6340bd1c5cae206e84dd26223e702b98aef))

## [2.0.5](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.4...v2.0.5) (2026-11-20)


### Bug Fixes

* **provider:** skip unroutable endpoints, escape TXT quotes, keep unset TTLs, cap error bodies ([#212](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/212)) ([e6dbe80](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/e6dbe808fa0de630a99e3583ceebca603471fecc))


### Documentation

* **deploy:** stop manifest overwriting credentials Secret, add EndpointSlice RBAC ([#213](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/213)) ([e7d3bc1](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/e7d3bc136c9258d742b25ccb2519ebd56f2b6f4a))

## [2.0.4](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.3...v2.0.4) (2026-11-16)


### Dependency Updates

* bump the go-modules group with 9 updates ([#210](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/210)) ([cdeef39](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/cdeef39736ee6be9f74a9308d663b67a2ba4cd88))

## [2.0.3](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.2...v2.0.3) (2026-11-15)


### Dependency Updates

* bump distroless/static-debian13 from `25ac8f0` to `aafe993` ([#209](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/209)) ([4555b42](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/4555b4288e41755428d34622e798aebb7f22fe38))
* bump Go to 1.27.4 for GO-2026-6859 ([#208](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/208)) ([0030d0e](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/0030d0ef40e69f9970ce448a620c4ddb39c4e73a))
* bump the go-modules group with 6 updates ([#206](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/206)) ([fa6f1d4](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/fa6f1d43b95ea9b5cf2d9726576756770ff8d254))

## [2.0.2](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.1...v2.0.2) (2026-11-02)


### Dependency Updates

* bump distroless/static-debian13 from `18f4cc2` to `25ac8f0` ([#199](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/199)) ([a0bce36](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a0bce36751a4207bb069b99c78d6fd4729613862))
* bump go.yaml.in/yaml/v3 ([#200](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/200)) ([2439142](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/2439142a95d0019c0880bd92bdbd45f540c342af))

## [2.0.1](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v2.0.0...v2.0.1) (2026-10-31)


### Bug Fixes

* use the /v2 Go module path for the 2.x releases ([#196](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/196)) ([e8b6509](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/e8b6509e3a9c7d61a7d1fec6bfa642245ae3add8))

## [2.0.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.5.2...v2.0.0) (2026-10-31)


### ⚠ BREAKING CHANGES

* drop PowerAdmin API v1 support ([#193](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/193))

### Features

* drop PowerAdmin API v1 support ([#193](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/193)) ([fc09d38](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/fc09d38da8a8985cb910d10ef1f11754066144b2))


### Documentation

* add upgrade notes for 2.0.0 ([#195](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/195)) ([bde960f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/bde960fdb6c96cab3da70c8fb6c63b0d89d9ae20))

## [1.5.2](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.5.1...v1.5.2) (2026-10-31)


### Dependency Updates

* refresh indirect Go modules and pin the goreleaser distroless image by digest ([#191](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/191)) ([070833b](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/070833b7609e1ac5eeb08dee671092699e1c6a5d))

## [1.5.1](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.5.0...v1.5.1) (2026-10-31)


### Bug Fixes

* **provider:** treat a 409 on record create as already existing ([#188](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/188)) ([c88e79c](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/c88e79ce20edfb5e14b03253d5d09aafd243f54d))


### Dependency Updates

* bump external-dns to v0.24.0, x/net to v0.62.0, Go to 1.27.3 and distroless to Debian 13 ([#190](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/190)) ([25f3235](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/25f3235f25fda313995f3f497bb79878dd9f44e4))
* bump github.com/prometheus/procfs ([#187](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/187)) ([2519d08](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/2519d082668f3d52d86e7d781d2fa346972479ac))

## [1.5.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.19...v1.5.0) (2026-10-20)


### Features

* warn when API v1 is configured and explain a 410 from PowerAdmin 4.5.0 ([#184](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/184)) ([baf8548](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/baf8548a63d2c30e9234440c615b7661a97568dd))


### Dependency Updates

* bump golang from 1.26.8-alpine to 1.26.9-alpine ([#181](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/181)) ([dfb0670](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/dfb0670ddc75cde4e1c597bfbda9a02632afb52f))
* bump the go-modules group across 1 directory with 10 updates ([#182](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/182)) ([befdac1](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/befdac16640afbab7b0c997f2b7b30182428b03e))

## [1.4.19](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.18...v1.4.19) (2026-10-06)


### Dependency Updates

* bump the go-modules group with 2 updates ([#172](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/172)) ([fdccc67](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/fdccc675b06e06cf988f021f399de7c443d4650c))

## [1.4.18](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.17...v1.4.18) (2026-09-29)


### Dependency Updates

* bump github.com/aws/smithy-go from 1.28.1 to 1.28.2 ([#168](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/168)) ([6b655d4](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/6b655d4ffd4b71695a87894d254ca35ea32b4dbf))
* bump golang from `ce864e7` to `8ac98ca` ([#166](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/166)) ([519e5b8](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/519e5b8f9cd9d7ac1ce0becb5430f3d0a3334e40))
* bump the go-modules group across 1 directory with 8 updates ([#170](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/170)) ([1720a45](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/1720a457a2997379d1d276de084d28a75e663130))

## [1.4.17](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.16...v1.4.17) (2026-09-16)


### Dependency Updates

* bump the go-modules group with 4 updates ([18d74bc](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/18d74bc76bd3ebec8bd26f1c6cceb70f0db454b5))

## [1.4.16](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.15...v1.4.16) (2026-09-13)


### Dependency Updates

* bump the go-modules group with 23 updates ([#159](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/159)) ([96d8d47](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/96d8d473099ea5e401c9aaadb0be57b53c9cd7dd))

## [1.4.15](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.14...v1.4.15) (2026-09-06)


### Dependency Updates

* bump the go-modules group with 5 updates ([#156](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/156)) ([a00efae](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a00efae0fba33c1bdd67e25cf65f4611fab73cd7))

## [1.4.14](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.13...v1.4.14) (2026-09-06)


### Dependency Updates

* bump golang from 1.26.7-alpine to 1.26.8-alpine ([#154](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/154)) ([52dd79b](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/52dd79bf1d2318b32cb880086a9700316a34fdc0))

## [1.4.13](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.12...v1.4.13) (2026-08-30)


### Dependency Updates

* bump the go-modules group with 18 updates ([#150](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/150)) ([d8daf92](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/d8daf9210d8e7f550cdd2f98e9d2ee8a1342439f))

## [1.4.12](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.11...v1.4.12) (2026-08-24)


### Dependency Updates

* bump distroless/static-debian12 from `1b7b9f0` to `afa5c87` ([#140](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/140)) ([9fb0532](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/9fb0532415b838473bf2c99ce92edcd6cd12ba7a))
* bump github.com/aws/aws-sdk-go-v2/service/route53 ([#147](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/147)) ([5e0590c](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/5e0590c825b6e361a26015fb0b4466989bdc5826))
* bump golang from 1.26.6-alpine to 1.26.7-alpine ([#139](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/139)) ([22b7def](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/22b7def6ecbea4f6d5f44d51f53acf6293080072))
* bump the go-modules group with 24 updates ([#142](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/142)) ([56f83cf](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/56f83cf245cb419016fa6dff60ed99ac747a1625))

## [1.4.11](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.10...v1.4.11) (2026-08-22)


### Dependency Updates

* bump golang from `af8d674` to `3889b42` ([#136](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/136)) ([059190a](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/059190a9163cd639a93279836b6aeed582e09c8c))

## [1.4.10](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.9...v1.4.10) (2026-08-18)


### Dependency Updates

* bump github.com/go-openapi/jsonreference from 0.21.5 to 1.0.0 ([#133](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/133)) ([022206d](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/022206dd433e81c8e3af15b70149c8dfa901703d))
* bump google.golang.org/protobuf ([#132](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/132)) ([97df741](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/97df741d2b17f3f78088b5e0e3e2f87d1dbc783c))
* bump the go-modules group with 3 updates ([#131](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/131)) ([25b76ac](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/25b76ac86ca71e0d47fa104c0e21f55df5f080d9))

## [1.4.9](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.8...v1.4.9) (2026-08-15)


### Dependency Updates

* bump the go-modules group with 21 updates ([#129](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/129)) ([7efa19a](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/7efa19a34ccd60936a7844437a205c3259e8df5e))

## [1.4.8](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.7...v1.4.8) (2026-08-15)


### Dependency Updates

* bump golang.org/x/mod to v0.40.0 ([#122](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/122)) ([13366ee](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/13366ee77dd5457601646fa95d991690bbca7d8d))


### Documentation

* note that API v1 is unavailable from Poweradmin 4.5.0 ([a0dfdc6](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a0dfdc67098316285f164391fd124dd4598304ee))

## [1.4.7](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.6...v1.4.7) (2026-08-14)


### Bug Fixes

* update Go to 1.26.6 for six standard library vulnerabilities ([#118](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/118)) ([01414d1](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/01414d187772a021842d0c42b18bbd3fb62b0fce))


### Documentation

* correct Go 1.26.6 compatibility row to 1.4.7 ([#120](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/120)) ([dc37611](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/dc376112140a7e063a34319ff3f87c02fa60771c))

## [1.4.6](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.5...v1.4.6) (2026-08-14)


### Dependency Updates

* bump distroless/static-debian12 from `f5b485e` to `1b7b9f0` ([#115](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/115)) ([707a50f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/707a50f070fb1e40024da8c2ae013f769199bef3))

## [1.4.5](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.4...v1.4.5) (2026-08-04)


### Dependency Updates

* bump github.com/prometheus/client_golang from 1.24.0 to 1.24.1 ([#109](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/109)) ([d4717c5](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/d4717c50e6262872402921378bc2c1df01778b06))

## [1.4.4](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.3...v1.4.4) (2026-07-28)


### Dependency Updates

* bump github.com/prometheus/client_golang from 1.23.2 to 1.24.0 ([#104](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/104)) ([e778d90](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/e778d9019ded679cbea36d6a36a6f19005db4130))

## [1.4.3](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.2...v1.4.3) (2026-07-26)


### Documentation

* extend compatibility table to Poweradmin 4.4.x ([36c9227](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/36c922774e2ec878d78066184ba1db99b9478e12))

## [1.4.2](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.1...v1.4.2) (2026-07-17)


### Bug Fixes

* bump golang.org/x/net to 0.56.0 and golang.org/x/text to 0.39.0 for CVE-2026-46600 and CVE-2026-56852 ([#96](https://github.com/poweradmin/external-dns-poweradmin-webhook/issues/96)) ([22e1c2b](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/22e1c2b0b32e27ffea7283e80cf7dd1cf1bc9fa8))

## [1.4.1](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.4.0...v1.4.1) (2026-07-10)


### Bug Fixes

* reject record responses without a record object and cap response body reads ([5e5efef](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/5e5efef68d514ca84731e2d3eaf7d17450fc9a89))

## [1.4.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.3.0...v1.4.0) (2026-07-09)


### Bug Fixes

* accept string and null disabled values, verify delete responses, trim base URL slash ([0dd36d5](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/0dd36d52555f24ff772b9e2efedcb9cc94b1caef))
* aggregate multi-target record sets and reconcile target changes on update ([9a9e162](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/9a9e16205e19937936fb17f8626cacad22e2d69e))
* decode record IDs as numbers or strings so agent-backend PowerAdmin deployments can sync ([bdd4b08](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/bdd4b08181f3652a484b0676540d5d813ed7e279))
* decode v1 create response disabled field with FlexBool ([ac516b4](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/ac516b4e8657315f155ea753a54db487f8a1f227))
* drop unsupported and apex NS endpoints and trim CNAME targets in AdjustEndpoints ([e59c5e6](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/e59c5e67befe168a3fcb4834d0f5c15688d73d1d))
* expose only filter-matching records when a parent zone is admitted ([25afe03](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/25afe03e61174708ac9b21f157ab292f0af962ca))
* expose unconfigured TTL when a record set has mixed TTLs so drift is repaired ([250bf78](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/250bf78ef107613adec709635d27fcb6586e1561))
* fail Records when a zone listing errors instead of returning a partial view ([9cd280f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/9cd280f872c4f029f61e650fb3df90a45829fddc))
* guard zone cache with a mutex, evict removed zones, delete before create ([04a041f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/04a041f829fff6bde441c33886ca57689b5fad3c))
* hide disabled records from external-dns and re-enable them instead of duplicating ([d906f55](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/d906f55ab850e9cb279969db6490f3132b10c819))
* raise default write timeout so a slow multi-zone records sweep is not cut off ([9918050](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/99180506816a05f2d575c2d04a2cde16e0fb9239))
* refuse HTTP redirects so writes are not silently converted to GETs ([65506eb](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/65506ebb132f8c68dc7d11ee5534c3e9be993b8c))
* require label boundary and canonical names when matching zones ([8892743](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/88927436781ba60ba2ecb4958ad58b7836ad4b89))
* send the full DNS name in record updates so apex updates are not renamed to @.&lt;zone&gt; ([d08feb0](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/d08feb05c5c69b4d636ed2062df76a6e761594d3))
* skip records shadowed by a more specific zone in Records ([ae973e6](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/ae973e638210be46120f0899cc2f4c04a3332dca))
* store SRV priority separately, reject malformed MX/SRV targets, trim only one TXT quote pair ([a7aaf7b](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a7aaf7b1e8279c51cf29d4690ebf44721d083ef4))
* validate regex domain filter cleanly and check PowerAdmin reachability in readyz ([f8bccf9](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/f8bccf98ad87537b6b13d41f36fbc199b8d8d32a))


### Miscellaneous Chores

* release 1.4.0 ([af800ad](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/af800adfd7e608c386efaeba261014e2c767baa8))

## [1.3.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.8...v1.3.0) (2026-05-30)


### Features

* support LUA record type for GSLB ([30edd55](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/30edd552402878f059f68fb5526046917324d478))
* support LUA record type for GSLB ([df6bbaf](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/df6bbafb00474cc17ccf30ec12417ba3b139e69f))

## [1.2.8](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.7...v1.2.8) (2026-05-30)


### Bug Fixes

* idempotent record delete on 404 and typed API errors ([113616f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/113616f1b55b66c3d56f8989c2229a9b915357f1))
* treat 404 on record delete as idempotent and surface typed API errors ([920b88a](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/920b88ae3752df0d2925e2cb9c831c09aff2291e))

## [1.2.7](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.6...v1.2.7) (2026-05-24)


### Bug Fixes

* bump golang.org/x/net to v0.55.0 to address GO-2026-5026 ([a91ae01](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a91ae016dc89b06f5b3828ec8c50cbed204c212d))
* bump golang.org/x/net to v0.55.0 to address GO-2026-5026 ([51b0e90](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/51b0e906b64fb1522c398319b120db71845be6a4))

## [1.2.6](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.5...v1.2.6) (2026-05-10)


### Bug Fixes

* address GO-2026-4918 HTTP/2 CONTINUATION infinite loop ([8a73d16](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/8a73d16361d15e2e0b6a672e3816a6a900557323))
* bump golang.org/x/net to v0.54.0 and go to 1.26.3 for GO-2026-4918 ([30b4ed1](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/30b4ed13a075f34c446306e3aae5e431d7158da6))

## [1.2.5](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.4...v1.2.5) (2026-04-28)


### Bug Fixes

* drop deprecated cosign --output-certificate from signs config ([13b61c0](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/13b61c0fa5c298521838fd68c992821dec8eb04d))
* drop deprecated cosign --output-certificate from signs config ([800319c](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/800319cf3d075ccf1a27a3be709d4efba2be7a8d))

## [1.2.4](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.3...v1.2.4) (2026-04-27)


### Bug Fixes

* pin GitHub-owned actions by commit SHA ([9ba028e](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/9ba028e884b0fda6e1581a89d27cc6beda8c22e4))
* pin GitHub-owned actions by commit SHA ([4e6e418](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/4e6e41806641bf51e5cf51328445c15c60eab51c))

## [1.2.3](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.2...v1.2.3) (2026-04-13)


### Bug Fixes

* bump golangci-lint to v2.11.4 for Go 1.26 compatibility ([413aa38](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/413aa38182db9faba95d834b420f794c7bed5e4e))

## [1.2.2](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.1...v1.2.2) (2026-03-25)


### Bug Fixes

* use TARGETPLATFORM arg for binary path in GoReleaser Dockerfile ([3f0b5cd](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/3f0b5cdd365e8bf99b23ce21c902d52876db1d7e))

## [1.2.1](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.2.0...v1.2.1) (2026-03-25)


### Bug Fixes

* use pre-built binary in GoReleaser Docker build to fix missing go.sum ([a843a74](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/a843a747dc8db677d0c269e667b1830eb4f18537))

## [1.2.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.1.2...v1.2.0) (2026-03-25)


### Features

* support PowerAdmin v2 wrapped API response format for records list ([74a8189](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/74a8189350b96639b3f0eb43b9517830da0d914a))

## [1.1.2](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.1.1...v1.1.2) (2026-03-13)


### Bug Fixes

* keep .git/ in Docker build context for version metadata ([8a576fb](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/8a576fb6dfb8682ac5cd7b8858e38b5a838d9000))

## [1.1.1](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.1.0...v1.1.1) (2026-03-06)


### Bug Fixes

* resolve FlexBool unmarshalling and TXT record quoting issues ([c7ebdde](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/c7ebddeba9832a0307c4b5f1049dd271c7259002))

## [1.1.0](https://github.com/poweradmin/external-dns-poweradmin-webhook/compare/v1.0.3...v1.1.0) (2025-12-06)


### Features

* enable backward compatibility with PowerAdmin API v1 ([abf2d5f](https://github.com/poweradmin/external-dns-poweradmin-webhook/commit/abf2d5f3d4f1555716d490e96555b53383aed5ad))

## [1.0.3](https://github.com/poweradmin/external-dns-poweradmin-plugin/compare/v1.0.2...v1.0.3) (2025-12-06)


### Bug Fixes

* switch to distroless base image for smaller footprint ([b50ad7f](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/b50ad7f84b3c4d78c7fdf5cd6d34e47827f9894c))

## [1.0.2](https://github.com/poweradmin/external-dns-poweradmin-plugin/compare/v1.0.1...v1.0.2) (2025-12-06)


### Bug Fixes

* add Dockerfile.goreleaser for GoReleaser builds ([eb1b9e8](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/eb1b9e8cd3ca6a86ed563b943be868d9c74617cf))

## [1.0.1](https://github.com/poweradmin/external-dns-poweradmin-plugin/compare/v1.0.0...v1.0.1) (2025-12-06)


### Bug Fixes

* add cmd/webhook/main.go and fix .gitignore patterns ([cf9408a](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/cf9408a3bfcc08dbefff570fad5dfc1b37c67d7b))

## 1.0.0 (2025-12-06)


### Features

* add external-dns webhook provider for PowerAdmin ([329ab96](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/329ab96a482c47e98a924b5bc76ca9477392ce37))


### Bug Fixes

* preserve target multiplicity in multi-target record updates ([fc297a1](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/fc297a1e8b607d2794d9fc202c1270bcc28a01d4))
* **provider:** match records by full DNS name instead of short name ([84bda25](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/84bda256dd34c539d87b3b2e9cc8104353d9093e))
* resolve multi-target update and domain filter issues ([6f0507b](https://github.com/poweradmin/external-dns-poweradmin-plugin/commit/6f0507bfab10fd27712e70a351821fb8c9661de0))
