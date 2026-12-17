# Changelog

All notable changes to this project will be documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).
This changelog is generated automatically based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## [0.9.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.8.0...v0.9.0) (2026-12-10)


### Features

* adds instructions of deploy on top of foundation ([#812](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/812)) ([03e0842](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/03e08426813838fc5ce762a10ae8904662d05dcb))
* **deps:** Update Terraform Google Provider to v8 ([#913](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/913)) ([c764622](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c7646227b50312bbbd28895bd05cd329102f5d7f))


### Bug Fixes

* removes cached renovate file ([#926](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/926)) ([32a632c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/32a632c5d798b22dc6c39d51535a0d79cef7db38))
* resolve sources of CI flakiness and IAM propagation issues ([#740](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/740)) ([9fcaaa6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/9fcaaa69cb8acdc59ba7ebd721db7cef01ecec43))

## [0.8.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.7.0...v0.8.0) (2026-11-17)


### Features

* add cymbal-shop standalone single-project example and test harness ([#783](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/783)) ([bb63280](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bb632804aeef9a463a4f639d88c048ea753b7bc5))
* add default network_tags for Foundation Cloud NAT egress ([#823](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/823)) ([928bc1a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/928bc1a39d639fc2718b405cb65e84de99db988b))
* adds cloud nat ([#811](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/811)) ([aa7f5a8](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/aa7f5a8969f66349ad44019bbbcb8464e9a14b38))
* adds sandbox support on standard cluster and gvisor config ([#791](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/791)) ([904297b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/904297b6aa39395bc22d038cb86c0fc114872bbe))
* changes path modules refs to terraform registry ([#831](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/831)) ([6677d89](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6677d894f7e13390ea7687fbe67113bc4f4a3398))
* **examples:** add mortgage agent single-project end-to-end example ([#781](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/781)) ([d07b920](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d07b9206b04cc629d1331793c2cba56f1880e79d))
* **helper:** add multi-repo microservice deployments for cymbal apps in eab-deployer ([#792](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/792)) ([c6dc606](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c6dc606f2d6d7be256a71f89f4641bde157c5231))
* migrate cymbal-bank standalone single-project example and modernize test harness ([#775](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/775)) ([4254147](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/42541470ce5d4a6b0b1d2eabf2f5dccfc7d2d54d))
* **mortgage:** add agent identity (SPIFFE) support to mortgage standalone example ([#841](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/841)) ([dcc1be1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/dcc1be1d99220ed2feb5d88433ac1e621eaf53a3))
* updated referenced docs ([#832](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/832)) ([acaffde](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/acaffde07a6a37ad6aeaaa1c7e219b4bd815db0b))


### Bug Fixes

* adds bin authz builder sa ([#810](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/810)) ([feb26fa](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/feb26fa544fe1701351288ab570467dd9af7f2de))
* adds var environment ([#875](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/875)) ([a234b68](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a234b68fb1b7dc28228b55a473ab3f4564a70b32))
* **deps:** bump github.com/klauspost/compress from 1.18.0 to 1.18.7 in /helpers/eab-deployer ([#806](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/806)) ([3ee50c4](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3ee50c4ec83542abe27388217981a8034e577574))
* **deps:** Update helpers/eab-deployer deps ([#872](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/872)) ([aa1e5d6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/aa1e5d6cd1a2b7b47cfde81ba1de46d7a10a970a))
* enables default verify ([#780](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/780)) ([3c34242](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3c342421dfe44c360da1d67ef059eb10d3108744))
* **fleetscope:** pin policy controller version to 1.24.1 ([#844](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/844)) ([1a5431a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1a5431a4235b1452fea770c9fcb513ed909bfa3e))
* optional vpc-sc artifact registry ([#876](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/876)) ([20e0246](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/20e0246d3878ff58fee2ad992e4c28f8d4a402df))

## [0.7.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.6.0...v0.7.0) (2026-09-25)


### Features

* adds agent.md file ([#773](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/773)) ([2f41a31](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2f41a3123872f8c3ea9826f130a1e57e038579dd))
* updates helper deployer ([#760](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/760)) ([7df26e5](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7df26e5606d3ba0d1aa1d6870dded62582353040))


### Bug Fixes

* adds variables on cloud deploy for config map ([#778](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/778)) ([94f9b8a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/94f9b8abad97351c8839e6884b4f106dc5c6a993))
* bumps gemini model since 2.0 is deprecated ([#777](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/777)) ([e203f62](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e203f62e5b8218f31784b1fcfa8bb6eb92f78457))
* updates harness documentation ([#774](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/774)) ([5d4f760](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5d4f760c6ea93c2446a34696af8032b7c7709a95))

## [0.6.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.5.0...v0.6.0) (2026-09-11)


### ⚠ BREAKING CHANGES

* **deps:** Update Terraform terraform-google-modules/bootstrap/google to v13 ([#767](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/767))
* adds single project agent ([#742](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/742))
* refactor modules ([#732](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/732))

### Features

* add Network Connectivity Center connection support in the examples ([#746](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/746)) ([e938003](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e938003d231513a3734fb7559bac01a49fc94c24))
* adds hello world single project example ([#737](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/737)) ([fe3c3ff](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fe3c3ffeb30ebe5d671c24afaae4d465b7af1116))
* adds hub network and star ncc ([#745](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/745)) ([28341d2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/28341d216e3f527d34d3008685f746c78092ddc9))
* adds ncc on single project examples ([#750](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/750)) ([476433a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/476433afdcd3f37c92f94b6bd2cb85b98eb82213))
* adds single project agent ([#742](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/742)) ([4c7bddc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/4c7bddcc0266d83bcbd8784df986cf3e0e63b899))
* adds single project llm model ([#738](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/738)) ([3914c06](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3914c06a88b597bc39d6b79add1b4f5403e88a1b))
* refactor modules ([#732](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/732)) ([405c3dc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/405c3dc50f27e7324862a718627e605510c7710f))


### Bug Fixes

* adds variables comments ([#754](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/754)) ([7969ff6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7969ff66cf2e893b7ccbddf137cda532fc893e96))
* **deps:** bump dependencies in helpers/eab-deployer ([#749](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/749)) ([7bdd2c5](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7bdd2c5eb9a3bcf32d7afbc93504a74a460f0646))
* **deps:** Update dependency google-auth to v2.57.0 ([#584](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/584)) ([336b9a0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/336b9a0f7b379ef27fadbdc43b7532797b01b1f0))
* **deps:** Update Terraform terraform-google-modules/bootstrap/google to v13 ([#767](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/767)) ([54ce854](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/54ce854de4b08689d76fbafbd8ea19909b606b16))
* fix environments to be tested in single project examples ([#743](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/743)) ([113b90e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/113b90e09e5e4803b2ac9a43c30434b02879257f))
* updates readmes ([#747](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/747)) ([2b5d249](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2b5d2498886737ec2872b4c322d1e96b2012222b))

## [0.5.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.4.0...v0.5.0) (2026-08-10)


### ⚠ BREAKING CHANGES

* moves modules to root ([#705](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/705))

### Features

* moves modules to root ([#705](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/705)) ([9b56a65](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/9b56a65385679132c6fe52c89aef3e2d0d2e709a))

## [0.4.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.3.0...v0.4.0) (2026-08-05)


### ⚠ BREAKING CHANGES

* bumps alloy db ([#480](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/480))
* **VPC-SC:** adds VPC-SC perimeter using workerpool without external IP address and egress/ingress policies ([#411](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/411))
* **deps:** Update Terraform GoogleCloudPlatform/cloud-armor/google to v4 ([#317](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/317))
* use gitlab self-hosted VM on ci - bootstrap stage ([#300](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/300))

### Features

* **3-fleetscope:** adding tests and docs for OPA policies  ([#389](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/389)) ([ed7cdcb](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ed7cdcb8054652e9ac538e96a7d7e87232a788be))
* **3-fleetscope:** use artifact registry remote repo for kueue installation ([#367](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/367)) ([b312215](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b312215170b1c9e730e0a5dd0de401d83f8e6580))
* add agent example ([#502](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/502)) ([0f0714b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/0f0714bde4961a386617a4fca176b8f969a3b8c4))
* add default infra to htc ([#519](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/519)) ([16f8ac7](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/16f8ac738536065cb711f60ca4837d636c8ba0a6))
* add hello world testing ([#326](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/326)) ([74af8c0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/74af8c069badac7e23db9ff9e12c2669b367b01a))
* add HTC example ([#434](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/434)) ([bcbe6a7](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bcbe6a75f499fe0bd3029fc1ea009bacf9af4939))
* add multiple credential type options for config sync git repo ([#314](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/314)) ([35ef757](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/35ef75785b80727735552f7a2ab8e8389bfac7b7))
* add optional worker pools and add support to self-signed certificates  ([#399](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/399)) ([7380b7a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7380b7a9f1ad9c530421f6dd720839f8dca9a6cc))
* adds binary auth ([#450](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/450)) ([ec9be15](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ec9be1504fcfa400a465a95c1e0b8e0702326ff8))
* adds helper deployment script ([#481](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/481)) ([86bae24](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/86bae247d0544abd769ff65f42e890a3a9a2d52c))
* adds integration tests for htc example ([#490](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/490)) ([7f67680](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7f6768044d520501583ebf5822718683f2332b89))
* adds llm model serving ([#530](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/530)) ([c44dd9e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c44dd9e658e0cc9010bd025a0377e8365a115505))
* adds retry on helper ([#494](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/494)) ([eb4b08a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/eb4b08af9220cec6ce838ce2fc1f6dfa0460903e))
* Adds SA created for pipeline at infra test ([#419](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/419)) ([dd68223](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/dd682238f09967d7db0e2f6e982c5d8b55c79524))
* Adds support to confidential nodes, adds confidential nodes example ([#446](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/446)) ([40e992f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/40e992f3efac0650446fee371651485fb0e46712))
* adds validations, replace_me placeholders ([#489](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/489)) ([bf0c6e6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bf0c6e6ce5ebc46e58a4cedf8c5b33c1df4c9a76))
* **appfactory:** use gitlab on 4-appfactory and update docs for other git providers ([#319](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/319)) ([c8d5c65](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c8d5c6590cde9714bda4a5eca018105c96ae8ff9))
* **appinfra:** replace CSR with Gitlab on 5-appinfra ([#325](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/325)) ([0c56f5a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/0c56f5a6af9219a28ee6aa59c588a08569360a6f))
* bumps terraform version and modules ([#683](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/683)) ([0e0de44](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/0e0de445a7c6ce2781470e9028033e1b6056418c))
* **CI:** add support for testing all environments in hello-world example ([#357](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/357)) ([5ec4161](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5ec4161e6a286ae02d0ac79a014ca55ac34e33d3))
* **CI:** ensure namespace creation in 3-fleetscope tests ([#384](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/384)) ([67b03e2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/67b03e2b894da805e0a795c7013eb11546bb1511))
* **CI:** use a gitlab repository for config-sync-repo ([#328](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/328)) ([4942b47](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/4942b471e3f087fb3a173ffa8c5fa6178c49f8ad))
* **cymbal-bank:** add namespace network policies and allow istio injection to be disabled on specific namespaces ([#403](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/403)) ([82bc6b5](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/82bc6b5c8103e0b0887fd7292c4d5a43d91e6a26))
* eab harness guide ([#682](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/682)) ([fe4e572](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fe4e5729ee923fa29774fa76310928cf292511a9))
* **hello-world:** enable gvisor ([#324](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/324)) ([d135783](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d135783f539641d96237cc2d290c737c7e13e4f0))
* **hpc-ai-training:** add AI training use-case to codebase ([#385](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/385)) ([286284d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/286284d8d76b6321e8f59ac529a5b1fb1d8deea2))
* **hpc-monte-carlo:** Separate HPC-specific infrastructure in their respective tenants ([#381](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/381)) ([aec65dd](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/aec65dd4ddcaf4ff1a2319569a8f6260f6601933))
* **HPC-monte-carlo:** use custom SA instead of compute SA ([#421](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/421)) ([7e6bd65](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7e6bd659d511e1ce4ce12fbe5455995e1f8a37be))
* **HPC:** add monte carlo simulation example to blueprint ([#360](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/360)) ([229110e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/229110e885560d985b8c2f31e6401b8aceb4afd1))
* **HPC:** add trigger int.cloudbuild.hpc.yaml ([#361](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/361)) ([b44f445](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b44f4458b960f3b93d98f1a7feb2cb7aa6fc57ac))
* use gitlab self-hosted VM on ci - bootstrap stage ([#300](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/300)) ([e8f9a1a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e8f9a1a0467eb649d4462325da0aa628e2c8a16c))
* use regional restricted node pool by filtering regions with regex ([#336](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/336)) ([d5cad74](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d5cad748482498ce7bbc794431e5f0e3c2a9f260))
* **VPC-SC:** adds VPC-SC perimeter using workerpool without external IP address and egress/ingress policies ([#411](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/411)) ([39c3fe0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/39c3fe0907b857a86ee171e55e8832a54f53ad4d))


### Bug Fixes

* adds buckets encryption ([#435](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/435)) ([57cef77](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/57cef7727c272c8b8cf4b8ab761ad7e4047e5523))
* adds cloudsql proxy white listed ([#720](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/720)) ([46586f0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/46586f097888aba498e58892f4339d0533c90374))
* Adds clusters name outputs ([#476](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/476)) ([3e38c5d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3e38c5d8ae9c5b92601e1ccf1e525694576f9878))
* adds explicit anthospolicycontroller api to be enabled ([#493](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/493)) ([dc84154](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/dc84154cdac4baade3c87b3a792296f1256bcc3d))
* adds logging bucket ([#426](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/426)) ([b44892b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b44892b62fbce3b77b8e9cbb4aa29ee168d68abb))
* adds retryable errors ([#727](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/727)) ([e36ba3b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e36ba3baf08692b1478a2704b9865520d383840b))
* bucket prefix, compute shared admin to network folder, tf-wrapper permission mode ([#499](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/499)) ([89f3d10](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/89f3d10cc1eef6254239a8697c70726399a1da8b))
* bump acm from 1.19 to 1.22 ([#479](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/479)) ([456e19f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/456e19f7f37257b2fd427d595f514f95db4e00f7))
* bumps gitlab machine image ([#458](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/458)) ([158c137](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/158c137c1d4a41a1c841ed3dd454a659c7c975f1))
* changes nip.io for sslip.io ([#514](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/514)) ([fb12d10](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fb12d10c995f2b935a7983fb03fdf49870fce9c4))
* **CI:** checks if error is due a previous renaming ([#432](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/432)) ([f2a887e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f2a887ea4203b920a8ff49026cd29a452d94ea3a))
* **CI:** pin gitlab version to 17 ([#428](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/428)) ([0b42af3](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/0b42af3e5d434a018c187e717355cea5fa3545e6))
* cymbal bank and cymbal shop deployment ([#548](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/548)) ([394b838](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/394b838255473106d57a95638c98babc8d916450))
* **deployer:** Remove Git operations from destroy logic ([#552](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/552)) ([2639239](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2639239a01450929a812b60bcf4a6b4f3a31d047))
* **deps:** Update cypress/included Docker tag to v14.0.3 ([#364](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/364)) ([eb98be1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/eb98be112a8f9c1c262caf3d018e7c2cbde5e8df))
* **deps:** Update debian Docker digest to 3528682 ([#375](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/375)) ([5d878d1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5d878d1b4da04d1843dc420973c3274564ac2531))
* **deps:** Update debian Docker digest to 6d87375 ([#392](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/392)) ([acbb8ae](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/acbb8ae8548ac4aea4d0d4822acf1c294421ea1a))
* **deps:** Update dependency urllib3 to v2.5.0 [SECURITY] ([#457](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/457)) ([6f4ef5a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6f4ef5aa920f8709427ffab5ef7830ddd3467128))
* **deps:** Update gcr.io/distroless/python3-debian12 Docker digest to 77ee7a4 ([#393](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/393)) ([5905ae2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5905ae2576d630e5e08331d0d48bde7fa0248c85))
* **deps:** Update golang Docker tag to v1.24 ([#370](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/370)) ([99d7400](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/99d74001339cdaec2943c86fb87da1ff10576d19))
* **deps:** Update tensorflow/tensorflow:latest-gpu Docker digest to ef97f51 ([#388](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/388)) ([d1ba680](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d1ba680cece05701147a5fc6d1f7f0af79e05966))
* **deps:** Update Terraform GoogleCloudPlatform/cloud-armor/google to v4 ([#317](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/317)) ([11e0821](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/11e0821d6834a3b7c2a546d1a509e15ce5754884))
* **deps:** Update Terraform GoogleCloudPlatform/cloud-armor/google to v5 ([#374](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/374)) ([decb7da](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/decb7da7473ff2db2fc66abe607d31df79344670))
* **deps:** Update Terraform terraform-google-modules/bootstrap/google to v11 ([#318](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/318)) ([e561f51](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e561f51b3719db0744dbfba3f2d97889530c5e94))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v35 ([#349](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/349)) ([af85d69](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/af85d6943170abcc9d46ef068116002e3e4e4c47))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v36 ([#355](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/355)) ([862e6cb](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/862e6cb347ac2f624d3678fe3df57837fdd99a95))
* **deps:** Update Terraform terraform-google-modules/project-factory/google to v18 ([#322](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/322)) ([ef22bac](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ef22bacf81a11890ffce890e2d5cb6b370fbf1db))
* enables bucket versioning ([#430](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/430)) ([882a51b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/882a51bc2ee5f1cc6b374fafa7175b0c268ce77c))
* Ensures bucket encryption   ([#475](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/475)) ([a7f2eba](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a7f2eba14e6f9beff56e5a4039d50f5575f2ced1))
* examples/hpc/6-appsource/fsi-montecarlo-on-batch.yaml ([#529](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/529)) ([fa3114b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fa3114be1718ef6fb9c8c70c3e381b35bcfac675))
* fix docker api version to 1.41 ([#706](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/706)) ([10c7d33](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/10c7d33fddd66b04774f67530dbae7474c04ff12))
* fix error openpgp:key expired ([#697](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/697)) ([c722c9a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c722c9a2173d248fe240ffb71e1fa4fc03d2d219))
* fix monte carlo simulation e2e tests ([#695](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/695)) ([fb9e109](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fb9e109a1893e73639f4767a55c655af1860acdd))
* Fix multiple envs test ([#474](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/474)) ([a2e2ef8](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a2e2ef8429ede26621779ee6491164df26bc4f1e))
* fixes code review issues ([#448](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/448)) ([cad8668](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/cad8668221452dca8b5473bc9b31470e3919e35c))
* fixes golang 8 check lint ([#497](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/497)) ([1e36cd6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1e36cd619d2ba3f68f0cefbf7c10b2001a27f181))
* fixes hello world example node selector ([#670](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/670)) ([f68a69f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f68a69fd22b1a0051f5d195798de07e1a8630dc7))
* fixing cymbal-bank signature error on e2e image and improve logs ([#344](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/344)) ([07a8106](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/07a8106b2dba5d23b87c15cde07311d2edc4fa05))
* **hello-world:** use more specific versions in hello world example images ([#376](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/376)) ([2ab29e3](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2ab29e32b3ee43a157c4ecce6087e4940e4d9686))
* helpers fixes ([#501](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/501)) ([27b7c74](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/27b7c74139cc5b6be5e804501e7903c2de575ab0))
* **kueue-installation:** follow up PR - make module more generic and remove comments ([#380](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/380)) ([bf28d9e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bf28d9edd30e3cf019a9b600d7fe560ce4dab10d))
* Migrate gsutil usage to gcloud storage ([#532](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/532)) ([bd4590e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bd4590ea94a57607917f3958eb2cbfd2d34c13de))
* remove duplicated apply ([#496](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/496)) ([781ba4b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/781ba4bc3ea82251d562871c590ef6c9c87c4714))
* update cymbal bank deploy instructions and tfvar examples ([#483](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/483)) ([a03c193](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a03c1937513349c781bfa13b92389eb919a7626f))
* Update READMEs ([#472](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/472)) ([ac88796](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ac8879657bde12600b96d42254e2b28271ab5d41))
* updating cymbal bank typos ([#482](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/482)) ([aae2cb5](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/aae2cb501d0a041a396f126cbdeb3a02bad9249b))


### Miscellaneous Chores

* bumps alloy db ([#480](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/480)) ([f323ce3](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f323ce37b7089eccc66e9e8235ae0bbc25028893))

## [0.3.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.2.0...v0.3.0) (2024-12-30)


### ⚠ BREAKING CHANGES

* **appinfra:** add github and gitlab support on 5 appinfra ([#298](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/298))
* moves code to examples folder ([#238](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/238))

### Features

* add cymbal shop  + cymbal bank deployment ([#260](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/260)) ([be36dee](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/be36dee32ddb39cb02172b4de818e7b1b8b119fa))
* add cymbalshop e2e test ([#275](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/275)) ([8296254](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/8296254c148f6da7ad1e02b88b5afc8e5caa1833))
* add github and gitlab support on 1-bootstrap ([#288](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/288)) ([a581a1e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a581a1ed20b45e4a84943bacb39bdde37dad0959))
* add gitlab and github support for repositories under 4-appfactory ([#290](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/290)) ([9ef31df](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/9ef31dfe0852c4adc038c8828717729a1395c600))
* add hello-world as the default application ([#247](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/247)) ([da26d9b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/da26d9b208cc8d064d03de993a6e599b1f676a4b))
* add local deployment docs for cymbal-shop and multitenant applications ([#272](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/272)) ([1c412aa](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1c412aa3ce3e27013db4cc86a7a3241678fc51f3))
* add single project example ([#261](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/261)) ([5ec49b3](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5ec49b3d1cbe91909d82fdf385e1e0d78ca8af00))
* **appinfra:** add github and gitlab support on 5 appinfra ([#298](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/298)) ([3c40ff2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3c40ff2f3cb352596d10ff07875136c5198d3995))
* **hello-world-example:** use arm nodes on development environment and x86 on staging/prod ([#279](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/279)) ([03b2db6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/03b2db6ad7d76b94212c08ac3ff449ef2a19dbbe))
* moves code to examples folder ([#238](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/238)) ([211b381](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/211b3815fb95168eed9fc408d0cc599315d48b82))
* new app factory interface ([#255](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/255)) ([f101f8d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f101f8db35b16d50d8283927505e8eeb834d68ac))


### Bug Fixes

* adjust tf image cmd ([#265](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/265)) ([1953438](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1953438f2ee5f9f1df1f7430f88bdb1390d0fdbc))
* adjusting deploy with cloudbuild docs for examples ([#264](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/264)) ([a24a39f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a24a39f13bf25bcbeb6f6081ba885e77e22b1006))
* **deps:** Update gcr.io/cloud-builders/docker Docker tag to v20.10.24 ([#285](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/285)) ([2034ab0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2034ab0ae7a108ca2eee6844b67cf2f1fd2cb30c))
* **deps:** Update gcr.io/cloud-builders/docker Docker tag to v24 ([#286](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/286)) ([1aa7532](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1aa75327fcf9be90edcb350016ff4591053ecdd4))
* **deps:** Update golang Docker tag to v1.23 ([#305](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/305)) ([25c3272](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/25c32724f432a4788a2b6379f639986928134a71))
* **deps:** Update Terraform terraform-google-modules/bootstrap/google to v10 ([#292](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/292)) ([3d3d0b7](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3d3d0b76819cf8260b83d4fb2d01d62c08c9d57f))
* **deps:** Update Terraform terraform-google-modules/cloud-storage/google to v8 ([#263](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/263)) ([bda9f7c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bda9f7c74c3e09fd7f8512fd44e4e618ecdb35f0))
* **deps:** Update Terraform terraform-google-modules/cloud-storage/google to v9 ([#304](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/304)) ([bcbceff](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bcbceffc18b7241006609936d7c7bc9c7377b3b6))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v34 ([#271](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/271)) ([2535f87](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2535f875aca9fc55c74a69937a612e1f41f65fa7))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v35 ([#302](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/302)) ([d8e9504](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d8e9504fedab69bd0d9fd6d18279ef1033a3eac0))
* fix compute sa roles ([#278](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/278)) ([2db1efd](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2db1efd6f96fd688f4409c6ee8451623e8bfcb1a))

## [0.2.0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/compare/v0.1.0...v0.2.0) (2024-09-27)


### Features

* **2-multitenant:** enable binauthz on AP and add test ([#207](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/207)) ([c3ccaa1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/c3ccaa1100e75ca489b2fafac97d7ed6944ad297))
* **4-fleetscope:** migrate to Workload Identity Federation for GKE ([#191](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/191)) ([dfdae3f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/dfdae3feb492f43aa8aa0bf414d6eaccecab1633))
* **4-fleetscope:** use fleet_app_operator_permissions ([#209](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/209)) ([5e4114a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5e4114a3ddeeed41274c2979189646a38e1f28d1))
* add app folder, remove allauthenticatedusers permissions for docker images and update local deployment docs ([#221](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/221)) ([99e5ede](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/99e5ede89d960d4621c548941a72b33ddd5d2fa9))
* add backend.tf instructions and cluster service accounts output ([#219](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/219)) ([7001a69](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7001a69fc52c6f94d6f6cfe7632a1ee1bfb53456))
* adds frontend app infra test ([#108](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/108)) ([d0110ec](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d0110ec99a842e3d3e443be9e3c8449b9de831f5))
* adds prefix at project and resources created at shared projects ([#231](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/231)) ([b7f66f6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b7f66f6e65d3dcd1e3a72c70997b2e785a1af955))
* **appfactory:** refactor appfactory to support multiple apps and nested parallel tests ([#112](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/112)) ([d87c954](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d87c954b355a17f16bf1e310421031d0ea9d31f9))
* **appinfra:** configurable envs ([#154](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/154)) ([1e1fa2e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1e1fa2ee6b9d10d935f5ccc47e9f5335448ba225))
* deploy with cloudbuild ([#237](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/237)) ([099bad5](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/099bad5915f59f5a1877465e03db0624e5653d6d))
* **deps:** Update Terraform Google Provider to v6 (major) ([#213](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/213)) ([58e500e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/58e500ef35c64c31518fc2ffece633488a266b31))
* first version of E2E tests ([#180](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/180)) ([44f4ffc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/44f4ffcacb11c892ab1407a35c9d3832972fff4b))
* granted cloud service mesh agent the necessary permission on ne… ([#162](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/162)) ([73028ab](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/73028ab77f935992788771b26ae5200e8e26a893))
* Input group name to fleet-scope for log viewing ([#155](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/155)) ([8064ecf](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/8064ecf52bfbd0ac3312cc27dec3e9faa5e9ccf1))
* **module:** ensure there are no external ips in the cluster nodes ([#212](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/212)) ([030cad1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/030cad1c20377a523c83eb4ef86e26409394aef2))
* **multitenant:** add certificate ([#179](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/179)) ([f5a31e3](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f5a31e3a48303c031b93a7ee074e6a5b370774b3))
* **multitenant:** add NAP & AP as cluster types ([#198](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/198)) ([31a9a7e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/31a9a7e5f3d61e160e2d8780f95fae338e03cd3e))
* **multitenant:** enable security_posture, dpv2, cost_allocation ([#135](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/135)) ([ae06552](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ae06552b76679c16d7950cf47a33035342364d5f))
* **multitenant:** enforce private cluster control plane ip address ([#214](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/214)) ([52edb3d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/52edb3d27b16ac67730fc7e26937bbac19cf2d0a))
* **multitenant:** make cluster project creation optional ([#117](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/117)) ([878a63e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/878a63e097c59159c85b554af552fb7c368f7af5))
* **multitenant:** refactor multitenant to be multi-app configurable ([#148](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/148)) ([64e8b40](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/64e8b40abe7b21e82993e0bd769f9a9cb4556a2c))
* Refactor integration tests 5-appinfra ([#169](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/169)) ([77263bf](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/77263bf23ad73da2d4f1a361a435066124a16b67))
* refactor step 6 integration tests ([#137](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/137)) ([5aa2981](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5aa29819ed4d58cc5bf098eadf7c2d9486d6c8eb))
* replaced cloudsql with alloydb ([#165](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/165)) ([27ec2d2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/27ec2d25d4cccd3bb8d391557a3e97e6ea074327))
* use namespaces created on fleetscope on cymbal-bank manifests ([#228](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/228)) ([1a4991f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1a4991f599bd6ab05924e156dbc4daa2fbb0eaee))


### Bug Fixes

* add minimum TF version requirements ([#168](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/168)) ([cf8a456](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/cf8a4566ca56adf4a9f3d5599ae51fe6009edd50))
* add permission, clarifications, dedup ([#160](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/160)) ([818f119](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/818f119653abd5302910e267ef8bf9024fe9f4be))
* Adds prefix at frontend namespace ([#248](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/248)) ([8131e86](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/8131e86fe605e4044d7155352874e03982fc4a75))
* **deps:** Update Terraform GoogleCloudPlatform/cloud-armor/google to v3 ([#227](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/227)) ([4056964](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/405696498191c3d59e62c5675a9098564aa9627f))
* **deps:** update terraform terraform-google-modules/cloud-storage/google to v6 ([#138](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/138)) ([3335013](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/33350133fa385916ecc5b89adbc2ff087d48b985))
* **deps:** Update Terraform terraform-google-modules/iam/google to v8 ([#241](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/241)) ([d784d89](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d784d89b022ea2eb4a00aa2e3ef3c512e3b61a76))
* **deps:** update terraform terraform-google-modules/kubernetes-engine/google to v31 ([#157](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/157)) ([0e7ed98](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/0e7ed980692c633b04cc813f4e041c7ef909e136))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v32 ([#205](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/205)) ([ab8b5b4](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ab8b5b494e8f5c6ccddfb64f5d169a4c9b4a9d41))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v33 ([#233](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/233)) ([fac40bf](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fac40bf78000bb2156af746a53ce897504ade94a))
* **deps:** Update Terraform terraform-google-modules/project-factory/google to v16 ([#211](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/211)) ([a2fdf6e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a2fdf6ec8aea79e5b511d14fa86d5cbf18a1f03f))
* **deps:** Update Terraform terraform-google-modules/project-factory/google to v17 ([#240](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/240)) ([d31f750](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d31f7505ee112f9d4fc0ad4ad06b54db8668bea2))
* **deps:** Update terraform-google-modules/project-factory v17 ([#246](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/246)) ([fe09967](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fe099677025fcd76217b9778eed59b529194fe09))
* fixes for lint ([#204](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/204)) ([7980e05](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7980e0510397493c75bcc167d03b904d6424c476))
* Fixes nonproduction name ([#235](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/235)) ([293b5fd](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/293b5fd085d61a1ec94616034995f4b93ca78f0a))
* fixes provider_metadata ([#249](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/249)) ([92ec3ae](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/92ec3aea2cb14b89f30d37cd5b9987c14e51ae3a))
* fixing production environment drift ([#250](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/250)) ([9c1b05b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/9c1b05ba1cff45d9efaed56f999d596ec4daeb32))
* **fleetscope:** add config_sync enable ([#244](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/244)) ([e166a00](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e166a000cef7961047f2295ac0d40bbbc2190847))
* **fleetscope:** depends on and separate poco membership ([#124](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/124)) ([1f7df6e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1f7df6e307b38dec0f34c658fda97704a215a6e4))
* **fleetscope:** serialize fleet feature enables ([#177](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/177)) ([a510901](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a510901123b904a0a5ebfaa14015b1df3d9aa078))
* Grants metric and trace roles to k8s agent, enables metric api ([#174](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/174)) ([7cb1d5f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7cb1d5f58a12e6e476c03e1ace2b1b47658b434a))
* migrate non-production to nonproduction ([#190](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/190)) ([204a0f6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/204a0f6cb4eafee62d483ce9050b9e0f2ea359d1))
* migrate to nonprod ([#243](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/243)) ([6776ceb](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6776ceb4e5bd345a0903e68561ee51919c65d5b1))
* **multitenant:** avoid 5.44.0 & 6.2.0 ([#229](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/229)) ([91f7b9d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/91f7b9d7cdd684df870305586e016c2bedfb17ab))
* **multitenant:** remove unused app service accounts ([#194](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/194)) ([a10a6e7](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a10a6e7d914dcd9e9f82aab0f19d580a837de92b))
* refactor 3-fleetscope, fetch remote state from 2-multitenant for variable values ([#225](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/225)) ([e30ba1d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e30ba1d7243c0780352e50f4eb848b28cc05f1d8))
* renames fleetscope and appfactory folders ([#218](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/218)) ([3f06411](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/3f06411dedb73fb8b8c3331be6357b85e38d1f1b))
* update team name ([#216](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/216)) ([496368b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/496368b2cd57b3066d9d2515cd49009a57e5efd8))

## 0.1.0 (2024-05-10)


### ⚠ BREAKING CHANGES

* Bootstrap test integration and change in buckets creation ([#41](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/41))

### Features

* **2-multitenant:** initial README, tfvar, and variable object ([#84](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/84)) ([6b28838](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6b28838ac414dd86ad3109affd93adcffd173872))
* add appfactory integration tests ([#59](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/59)) ([01dd44a](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/01dd44abae4b4d5e12ce5d440fcc3e04b0a1aaae))
* add cloud armor policy ([#48](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/48)) ([b2cc1af](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b2cc1af3ad3dd20db4700e8138bf9783cdda7f64))
* add cluster and fleet projects ([#25](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/25)) ([841e864](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/841e864dee434eb50f49e099c7808073b497da58))
* add GKE clusters and hub memberships ([#12](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/12)) ([7618b55](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7618b55e3f7069c9d02baebecaa19afeab3c497c))
* add integration tests 2-multitenant ([#91](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/91)) ([2948189](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2948189a02b6e7e014c94b55c45da18cdfa75019))
* Add multitenant integration test ([#46](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/46)) ([b8b1c10](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b8b1c10915e2d69cb4d6e62668e9ee4df30998e0))
* add node pool using surge strategy ([#19](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/19)) ([25a50fc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/25a50fce2177d2ca3bda2def89a7460607ae38d7))
* add phases 2-5 ([#9](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/9)) ([b71a3a9](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/b71a3a951eac9b0321134f085762ff1e83d9050a))
* add prerequisite VPCs and projects ([#11](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/11)) ([626867c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/626867c51f88f4a066fa0250b85c426f98563635))
* added acm: config sync and policy controller ([#31](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/31)) ([70200c1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/70200c191b03d08aea362bfbbc4dcd6d8d78bcad))
* added appfactory for other 5 apps ([#79](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/79)) ([1038c4d](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/1038c4d5a3568acba92daaf551e264e49881d237))
* added ci/cd pipeline for the frontend service ([#51](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/51)) ([7c1c50c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7c1c50cc6b979abb6b1c9da0be796553e96cf663))
* added cicd for accounts and ledger services for cymbal bank app ([#69](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/69)) ([8bfb465](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/8bfb465c4038bcd47058e0b4f3b0ed0bf41776dc))
* added cloud armor rule to block xss attack ([#58](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/58)) ([d47ff70](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d47ff709ae62843176b9eb2512d02271d655d7f1))
* added fleet scope and namespace ([#15](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/15)) ([f02c26f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f02c26f1f5db55439747fc15e2109f62243040ca))
* added fleet scope logging ([#26](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/26)) ([d2ec68c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d2ec68c185702a33ed5612468e984f2ad2cbc035))
* added gateway and asm ingress k8s resources ([#65](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/65)) ([5034fee](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5034fee639b8f2586bafea9b63f5245d24d6d939))
* added integration tests to the CI for the 5 other apps ([#78](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/78)) ([13615d0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/13615d09e25b7b66d5dd68e9f3e2e489c8855c1e))
* added k8s manifests for cymbal bank frontend ([#68](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/68)) ([a0dda5c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a0dda5cec8c4160ea635f9f0b548d72a84e38aaf))
* added labels, permissions needed for service mesh, and multi cl… ([#54](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/54)) ([0976081](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/097608112a08aae52a8b25e6a095d0acbb17b194))
* added multiclusteringress hub feature for use by multiclustergateway ([#24](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/24)) ([ae268bd](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/ae268bdbe17b7d59d80ee7954d5dc8a12b72d3e3))
* added namespace for accounts and ledger with label istio-injection ([#83](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/83)) ([d93659f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/d93659fff8fe240e1882bc974fbf43ba20869bef))
* added service mesh ([#27](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/27)) ([207e2bd](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/207e2bd0891de5297c0fe33229864508bf98409e))
* added sql database ([#72](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/72)) ([bc5ebec](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/bc5ebecaa8d55580311915f94d5e9233f90af1be))
* added virtual service and destination rule to allow for localit… ([#56](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/56)) ([84cff84](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/84cff84a1b9c0325e034d7b769590737c7641d50))
* adjusted sqli cloudarmor rule sensitivity level 1 to allow for cymbal bank app ([#85](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/85)) ([fca30d6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fca30d6504e9ebc781157a865d2e26609c7a2512))
* Application factory phase ([#38](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/38)) ([2e95d39](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2e95d39de98ef7a4c3e4ed97616e3891491dabf5))
* Application Source phase folder ([#42](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/42)) ([fc83bcc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/fc83bcc2b7a50242f625f0417397714b2e0b7a83))
* bootstrap phase ([#8](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/8)) ([06b47d7](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/06b47d7e8c0bb82d7a60a2b74b8888a5f45f575b))
* Bootstrap test integration and change in buckets creation ([#41](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/41)) ([6f5421e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6f5421eb4c99a0441ea081189814e7658192acc1))
* **cluster:** enable binauthz ([#36](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/36)) ([e6135dc](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e6135dc6ace4dbc786801552f403f46e84f26f4b))
* **cluster:** enabled balanced autoscaling ([#34](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/34)) ([cb43517](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/cb435173d8b28a7f53b0918e825699aa1e459830))
* **cluster:** switch to private cluster ([#35](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/35)) ([779db70](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/779db70652cf2a2ab87b2d4efe0b50c9e92778ac))
* create ip_address ([#50](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/50)) ([5c2c7b9](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5c2c7b944aa4c34670c86f45a4f5d0a7e54c5c2e))
* create multiple namespaces with namespace_ids, one namespace per scope … ([#40](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/40)) ([e59bb7f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e59bb7ffe99a670f555a39c59f039678bd7f83f4))
* cross_project_sa upstream ([#39](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/39)) ([7fcc0d9](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7fcc0d97f9f5dbaa7dc04b13c06546e904672dea))
* enable workload identity ([#49](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/49)) ([5dd8784](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/5dd8784124b0e0977fe00696da94f894c3554296))
* **fleetscope:** add poco pss-baseline and fleet_project_id ([#105](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/105)) ([a0ae960](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a0ae9609b04f5f273c4432314a72d6cb0f668be5))
* gateway and ingress ([#55](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/55)) ([e118ebb](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/e118ebb72a5ccefd3a1025c4c1b9ff2fcee064dc))
* initial fleetscope README, tfvar, and variable object ([#86](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/86)) ([4b6cec2](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/4b6cec222ef13720399187de78feff4510ca3d52))
* Integration tests fleetscope ([#61](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/61)) ([454618c](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/454618cb58989383332c6e913da5cd1907a2d556))
* moved db from 2-multitenant to 5-appinfra ([#96](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/96)) ([f197505](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f197505bea6ae6cb91d5c3d6261c4f7ff72bbd4e))
* switch to release gke module ([#37](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/37)) ([adbb4e6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/adbb4e6925f42344941219575acafb51e298e4c7))
* switched to use Cymbal Bank logo and title ([#76](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/76)) ([a1a0754](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/a1a0754dcfb70472e36839472de79fc584e800a1))


### Bug Fixes

* add stage 2 outputs ([#17](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/17)) ([f22d434](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/f22d434b05c74872a3fc9c1f4530c51bf8c94b2c))
* **appfactory:** add clouddeploy api to app admin project ([#114](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/114)) ([014b8da](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/014b8da9998d62f99de6759e1d09623ea70bfd83))
* **CI:** use larger collusion domain for eab_cluster_project suffix ([#100](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/100)) ([60497b1](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/60497b17bb76d7aee3740f8f92a153c2bcc7fbee))
* consolidate fleet into gke project ([#64](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/64)) ([69b2a91](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/69b2a9108c2d38dfd1a9a9b4bc560e318fe7b37c))
* **deps:** Update module github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test to v0.12.0 ([#14](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/14)) ([92d805b](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/92d805b23c35b19c60989d12ec7b9bc0084392d2))
* **deps:** Update module github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test to v0.12.1 ([#16](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/16)) ([6ceaaf0](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/6ceaaf0f360a3a50f79adc5181739384fbe1d57d))
* **deps:** Update Terraform terraform-google-modules/kubernetes-engine/google to v30 ([#18](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/18)) ([56c3360](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/56c3360788af251d30a75c2e7cacf4c8d3b075db))
* **deps:** Update Terraform terraform-google-modules/project-factory/google to v15 ([#118](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/118)) ([7aafd39](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/7aafd39dcf02b46a75bd7cfd7f9e7bd74bfee7e4))
* **fleetscope:** prevent possible race condition ([#106](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/106)) ([2a7637f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/2a7637f3af38e21a17ff18ac61efc0d72a722ab7))
* only create a single cluster in dev ([#23](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/23)) ([846f68e](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/846f68e928bd6ff640a807bc7de4269d624a2588))
* provider_meta and test boilerplate ([#6](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/6)) ([646dc9f](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/646dc9fe3029087cbd0ba65a527717b5bc0dedbd))
* use google_project_service_identity for servicemesh sa ([#66](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues/66)) ([1964445](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/commit/196444554d1045df2bd3dfa24d597e48543f1672))

## [0.1.0](https://github.com/terraform-google-modules/terraform-google-enterprise-application/releases/tag/v0.1.0) - 20XX-YY-ZZ

### Features

- Initial release

[0.1.0]: https://github.com/terraform-google-modules/terraform-google-enterprise-application/releases/tag/v0.1.0
