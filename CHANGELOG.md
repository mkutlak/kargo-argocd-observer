## [0.6.1](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.6.0...v0.6.1) (2026-12-15)

### Bug Fixes

* **chart:** appVersion 0.6.1 ([fbd8499](https://github.com/mkutlak/kargo-argocd-observer/commit/fbd849938ab5637ebedbe41c052e54549be9341f))
* **deps:** bump distroless/static-debian13 from aafe993 to 8ce6dd8 ([c516ec4](https://github.com/mkutlak/kargo-argocd-observer/commit/c516ec47207a0439172a91161e100245b0a88bd4))
* **deps:** bump Go to 1.27.5 ([dffc13a](https://github.com/mkutlak/kargo-argocd-observer/commit/dffc13a769bdeadf78c903c4670071e7cf297d69))
* **deps:** bump golang.org/x/net to 0.64.0 and the kubernetes group to 0.37.3 ([8a27f02](https://github.com/mkutlak/kargo-argocd-observer/commit/8a27f028101c77bad6590cad2babe62c83456cd4))

## [0.6.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.5.4...v0.6.0) (2026-11-18)

### Features

* **chart:** least-privilege RBAC, opt-in NetworkPolicy ([5e5f739](https://github.com/mkutlak/kargo-argocd-observer/commit/5e5f739eb6e3b96406b00600d9a103d738676e9a))
* promote only exact-match Freight from Synced Applications; add --require-stage-consent ([10e57a6](https://github.com/mkutlak/kargo-argocd-observer/commit/10e57a681187ce1c6c61dceeeefed46b919b4bd4))

### Bug Fixes

* **chart:** appVersion 0.6.0 - render guards, alert fixes, requireStageConsent ([11462f3](https://github.com/mkutlak/kargo-argocd-observer/commit/11462f39ed19003e8c6467165bc853ee7baedd5b))
* **deps:** bump Go 1.27.4, k8s.io 0.37.2, controller-runtime 0.25.3, client_golang 1.25.0 ([7a65290](https://github.com/mkutlak/kargo-argocd-observer/commit/7a65290d37936274501a2e34222eadaae7d839c0))

## [0.5.4](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.5.3...v0.5.4) (2026-10-09)

### Bug Fixes

* **chart:** appVersion 0.5.3 - image now carries a numeric user ([f8b7522](https://github.com/mkutlak/kargo-argocd-observer/commit/f8b7522aa72d7a37b884f864ffbebed8117dc278))
* **chart:** appVersion 0.5.4 - skips target-aware Stages (Kargo v1.12) ([f14058f](https://github.com/mkutlak/kargo-argocd-observer/commit/f14058f6ae0f63a7623042f04a21a1925917c691))
* **deps:** bump Go dependencies (k8s.io 0.36.3, client_golang 1.24.1) ([b1b4e22](https://github.com/mkutlak/kargo-argocd-observer/commit/b1b4e226dddfd36b7e0db2422260a9f2a12db1ad))
* skip target-aware Stages (Kargo v1.12) instead of failing Promotion create ([bd58f3b](https://github.com/mkutlak/kargo-argocd-observer/commit/bd58f3b00330b8236416fbca203c81863e637964))

## [0.5.3](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.5.2...v0.5.3) (2026-08-10)

### Bug Fixes

* pin numeric UID/GID in the image so runAsNonRoot is verifiable ([3f2fbde](https://github.com/mkutlak/kargo-argocd-observer/commit/3f2fbde6d2ac4ddcb3191e5906435122c31c2dce))

## [0.5.2](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.5.1...v0.5.2) (2026-07-03)

### Bug Fixes

* **chart:** appVersion 0.5.1 - image 0.5.0 predates the promotion-naming fix ([a93e4ac](https://github.com/mkutlak/kargo-argocd-observer/commit/a93e4ac216948fc765772fb16a8d22477788dff4))
* **chart:** appVersion 0.5.2 ([7d732c8](https://github.com/mkutlak/kargo-argocd-observer/commit/7d732c89b2ed714655521326e30fdadfa3b256b3))
* filter stage fan-out and demote repeated drift logging ([a19ab15](https://github.com/mkutlak/kargo-argocd-observer/commit/a19ab15ad579620989cf9d054842cdfab8abcab7))

## [0.5.1](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.5.0...v0.5.1) (2026-07-03)

### Bug Fixes

* name Promotions like Kargo so the Stage records them ([dc0f40c](https://github.com/mkutlak/kargo-argocd-observer/commit/dc0f40cfa6ad6ecaed008a7c47ffa67e0ea1ee15))

## [0.5.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.4.1...v0.5.0) (2026-07-03)

## [0.4.1](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.4.0...v0.4.1) (2026-07-03)

## [0.4.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.3.0...v0.4.0) (2026-07-03)

## [0.3.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.2.0...v0.3.0) (2026-07-02)

## [0.2.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.1.0...v0.2.0) (2026-07-02)

## [0.1.0](https://github.com/mkutlak/kargo-argocd-observer/compare/v0.0.0...v0.1.0) (2026-07-02)
