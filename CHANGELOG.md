# Changelog

## [0.8.1](https://github.com/kindlingai/open-npu/compare/v0.8.0...v0.8.1) (2027-01-01)


### Features

* **npu-tinyc:** let a resident command set program_bytes ([#96](https://github.com/kindlingai/open-npu/issues/96)) ([8951c03](https://github.com/kindlingai/open-npu/commit/8951c03cd8d9d1d8c8bf5e8cdf14d1bc54791cbf))


### Bug Fixes

* **npu-sim:** charge the measured time for a taken jump ([#94](https://github.com/kindlingai/open-npu/issues/94)) ([27df03c](https://github.com/kindlingai/open-npu/commit/27df03c8299a02495a3a851ef43973a6fc132a0f))
* **npu-sim:** order -0 before +0 in min and max on all hosts ([#97](https://github.com/kindlingai/open-npu/issues/97)) ([5e7e7fb](https://github.com/kindlingai/open-npu/commit/5e7e7fbb317421854efec03df921ca8595ad519c))

## [0.8.0](https://github.com/kindlingai/open-npu/compare/v0.7.2...v0.8.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* the crates, tools and libraries have new names. The variables of the simulator and the benchmark start with NPU_. A client and a server must have the same version.

### Features

* **npu-tinyc:** make a resident kernel from other kernels ([#90](https://github.com/kindlingai/open-npu/issues/90)) ([fa4c0a6](https://github.com/kindlingai/open-npu/commit/fa4c0a606780901dcf0ba9aa1d0d4578e7c8da7f))
* **npu-tinyc:** write a kernel and its files as one file ([#89](https://github.com/kindlingai/open-npu/issues/89)) ([532ed7a](https://github.com/kindlingai/open-npu/commit/532ed7a4c31304bf2acfc0f5afb4ffe1a665c3aa))
* go through a constant table in a segment with until ([#87](https://github.com/kindlingai/open-npu/issues/87)) ([47af091](https://github.com/kindlingai/open-npu/commit/47af091830c130235ee1cbb0d5126e86d2030d01))
* select rows after a start, and write a buffer again after a store ([#86](https://github.com/kindlingai/open-npu/issues/86)) ([d03ea3e](https://github.com/kindlingai/open-npu/commit/d03ea3e5abc59dd090a967978323d481b3af1915))
* select rows of a constant with a list ([#85](https://github.com/kindlingai/open-npu/issues/85)) ([a69a88f](https://github.com/kindlingai/open-npu/commit/a69a88f5cc4e517ce8eef09754bae298b4ee6cf9))
* start a load at a number of bytes from the kernel ([#84](https://github.com/kindlingai/open-npu/issues/84)) ([5af858e](https://github.com/kindlingai/open-npu/commit/5af858eca6853e9902dd514df01fb56dec61e095))
* use the open-npu names ([#91](https://github.com/kindlingai/open-npu/issues/91)) ([2c52e15](https://github.com/kindlingai/open-npu/commit/2c52e15b0640c96025a24a265256ce545d9f7a8f))


### Bug Fixes

* **npu-sim:** give selected loads their DRAM time ([#82](https://github.com/kindlingai/open-npu/issues/82)) ([1655067](https://github.com/kindlingai/open-npu/commit/165506733b9dc0886c3d21ab45b3f604a6b93c86))
* fill unwritten OCM with NaN in the simulator ([#88](https://github.com/kindlingai/open-npu/issues/88)) ([4865639](https://github.com/kindlingai/open-npu/commit/4865639fcef373128a77df476cede6976244e10c))
* **npu-tinyc:** let a def use a kept buffer between segments ([#93](https://github.com/kindlingai/open-npu/issues/93)) ([e2c7231](https://github.com/kindlingai/open-npu/commit/e2c7231f6a3596ed206549cfc7dbd287510f115c))

## [0.7.2](https://github.com/kindlingai/open-npu/compare/v0.7.1...v0.7.2) (2026-12-31)


### Bug Fixes

* **npu-sim:** fit the time model to all measured kernels ([#78](https://github.com/kindlingai/open-npu/issues/78)) ([51614a4](https://github.com/kindlingai/open-npu/commit/51614a452d85149af0a90838a901d794e378000e))
* **npu-sim:** limit the data that stores have on the way to DRAM ([#80](https://github.com/kindlingai/open-npu/issues/80)) ([8c8b264](https://github.com/kindlingai/open-npu/commit/8c8b26494b98b066d8363cf3942d3263425b122e))

## [0.7.1](https://github.com/kindlingai/open-npu/compare/v0.7.0...v0.7.1) (2026-12-31)


### Features

* **npu-tinyc:** a resident kernel can start its next command ([#76](https://github.com/kindlingai/open-npu/issues/76)) ([8de9efa](https://github.com/kindlingai/open-npu/commit/8de9efa456d1ab11744508901eb2ae0a22eb41cc))


### Bug Fixes

* a tensor can have a size up to 4 GB ([#74](https://github.com/kindlingai/open-npu/issues/74)) ([b9ab3a0](https://github.com/kindlingai/open-npu/commit/b9ab3a040719bb2e9233bb2bc175b88bb9f2cecb))
* **npu-sim:** share the DRAM rate over 8 channels and charge each microcode copy ([#75](https://github.com/kindlingai/open-npu/issues/75)) ([34aef9b](https://github.com/kindlingai/open-npu/commit/34aef9b942e2fed16c91b3b32da6095de0e23b26))
* the DRAM time of loads with short lines ([#71](https://github.com/kindlingai/open-npu/issues/71)) ([1540d9e](https://github.com/kindlingai/open-npu/commit/1540d9e715428fa304c0b9e3306a688672e50892))

## [0.7.0](https://github.com/kindlingai/open-npu/compare/v0.6.1...v0.7.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* `Format::Groups` replaces `Format::Group128` and `Format::Group16`. A product with weights from a table has at most 768 inputs.

### Features

* a kernel can set the size of its microcode in OCM ([#64](https://github.com/kindlingai/open-npu/issues/64)) ([f2c54f0](https://github.com/kindlingai/open-npu/commit/f2c54f0a522d4da00529ace815443e27e0bdaa3a))
* a view of a tensor can have a different element type ([#70](https://github.com/kindlingai/open-npu/issues/70)) ([7b499c3](https://github.com/kindlingai/open-npu/commit/7b499c3d4191411da6b79cab6fa5a7ca1d5fab21))
* add S8 activations, MXFP4 and FP8 weights with group scales ([#63](https://github.com/kindlingai/open-npu/issues/63)) ([6eb6b8c](https://github.com/kindlingai/open-npu/commit/6eb6b8c1ccbbafe8a0430026825d292382a9e8bc))
* load and store rows that a list selects ([#67](https://github.com/kindlingai/open-npu/issues/67)) ([438c86a](https://github.com/kindlingai/open-npu/commit/438c86af6b75b3ad7c9f58fbc4fcbd3dfdadeff1))
* minimum, maximum, subtraction and division of vectors ([#65](https://github.com/kindlingai/open-npu/issues/65)) ([5bfd81b](https://github.com/kindlingai/open-npu/commit/5bfd81bff4ec048ffb78ee872bc769eae0d5e9c8))
* resident kernels can move data between chips ([#62](https://github.com/kindlingai/open-npu/issues/62)) ([1266f6d](https://github.com/kindlingai/open-npu/commit/1266f6dbf3aed89730895fda9aecea5db46a9fd6))
* run segments and channels in one kernel ([#60](https://github.com/kindlingai/open-npu/issues/60)) ([5edd108](https://github.com/kindlingai/open-npu/commit/5edd10838ce36e87e1fb6928ee69b42bc96aad62))
* size the OCM ranges of the microcode from the programs ([#69](https://github.com/kindlingai/open-npu/issues/69)) ([3d13846](https://github.com/kindlingai/open-npu/commit/3d13846515cea77668432bb25f1c16f3fd2fc106))


### Bug Fixes

* repeat one value for full beats ([#68](https://github.com/kindlingai/open-npu/issues/68)) ([51ff3e4](https://github.com/kindlingai/open-npu/commit/51ff3e45434258a585f41b3d22cdf40efd219c6f))


### Performance

* keep the microcode of a loop in OCM ([#66](https://github.com/kindlingai/open-npu/issues/66)) ([3a4e16e](https://github.com/kindlingai/open-npu/commit/3a4e16ecb3bbc4f841484f857a2b815c146285a9))

## [0.6.1](https://github.com/kindlingai/open-npu/compare/v0.6.0...v0.6.1) (2026-12-30)


### Bug Fixes

* start each program at a full line ([#59](https://github.com/kindlingai/open-npu/issues/59)) ([82c42d5](https://github.com/kindlingai/open-npu/commit/82c42d55034afef1ad049bd1039d5108402ec817))
* write C2C kernels that the driver accepts ([#57](https://github.com/kindlingai/open-npu/issues/57)) ([e381be7](https://github.com/kindlingai/open-npu/commit/e381be7c38cdf3179f53fe08854f03c2d2a0cc7d))

## [0.6.0](https://github.com/kindlingai/open-npu/compare/v0.5.0...v0.6.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* the Ring builder, ChannelBuilder and the command npu-tinyc ring are gone. The kernels all_gather_ring.mxk and all_reduce_ring.mxk replace them.

### Features

* move data between chips in the kernel language ([#55](https://github.com/kindlingai/open-npu/issues/55)) ([7cea510](https://github.com/kindlingai/open-npu/commit/7cea5100eed73d797ec76bb9afcb0a2fb25444f5))

## [0.5.0](https://github.com/kindlingai/open-npu/compare/v0.4.0...v0.5.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* npu_tinyc::kernels, the Echo and Experts builders, the activation of a stage, the weight_lut patcher and the codebook tables are gone. Use Source::with_files to compile kernels that include other files.

### Code Refactoring

* remove kernels and model recipes from the compiler ([#53](https://github.com/kindlingai/open-npu/issues/53)) ([7adafde](https://github.com/kindlingai/open-npu/commit/7adafde8aab89756b0d56e56215ba17a27639d38))

## [0.4.0](https://github.com/kindlingai/open-npu/compare/v0.3.1...v0.4.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* **sim:** run kernels in a server ([#51](https://github.com/kindlingai/open-npu/issues/51))

### Features

* **sim:** run kernels in a server ([#51](https://github.com/kindlingai/open-npu/issues/51)) ([1a78c24](https://github.com/kindlingai/open-npu/commit/1a78c24b88ae510dbadd6fabbaca09fa78471857))


### Bug Fixes

* **sim:** do not wait for data of a later transfer ([#50](https://github.com/kindlingai/open-npu/issues/50)) ([f1c2a97](https://github.com/kindlingai/open-npu/commit/f1c2a97eae03e0c8d0610e8c0f30bfeb8923e6ca))

## [0.3.1](https://github.com/kindlingai/open-npu/compare/v0.3.0...v0.3.1) (2026-12-30)


### Features

* add 4-bit weights with custom values and a scale for each 16 ([#49](https://github.com/kindlingai/open-npu/issues/49)) ([1365a45](https://github.com/kindlingai/open-npu/commit/1365a4578d9ec181c2c0de819182240029da6fe6))
* run kernels without a device through the functions of the vendor runtime ([#47](https://github.com/kindlingai/open-npu/issues/47)) ([8ed254a](https://github.com/kindlingai/open-npu/commit/8ed254a92fa18327ba1e5cd9e1a5e0318872bb4a))

## [0.3.0](https://github.com/kindlingai/open-npu/compare/v0.2.2...v0.3.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* the elements of a command of qwen4_resident.mxk have new positions. Use `Source::commands` or `npu-tinyc commands` to find them.
* the elements of a command of qwen4_resident.mxk have new positions. Use `Source::commands` or `npu-tinyc commands` to find them.
* the elements of a command of qwen4_resident.mxk have new positions. Use `Source::commands` or `npu-tinyc commands` to find them.
* the elements of a command of qwen4_resident.mxk have new positions. Use `Source::commands` or `npu-tinyc commands` to find them.
* the elements of a command of qwen4_resident.mxk have new positions. Use `Source::commands` or `npu-tinyc commands` to find them.

### Features

* add products of bf16 weights and a kernel for recurrent state ([#37](https://github.com/kindlingai/open-npu/issues/37)) ([66dcf2a](https://github.com/kindlingai/open-npu/commit/66dcf2a6b289d06d00f18846a993ac8e4a0de5bc))
* add resident blocks that run ordinary kernels on command ([#36](https://github.com/kindlingai/open-npu/issues/36)) ([28bd8d7](https://github.com/kindlingai/open-npu/commit/28bd8d77141c781c530658d94091bbdb3c484060))
* add teng.lookup to the kernel language ([#46](https://github.com/kindlingai/open-npu/issues/46)) ([f230d4b](https://github.com/kindlingai/open-npu/commit/f230d4b0f78326fea79f3bb10ff050db6d458963))
* add the convolution of linear attention and chains of commands ([#41](https://github.com/kindlingai/open-npu/issues/41)) ([bae593c](https://github.com/kindlingai/open-npu/commit/bae593c5c55294de1d7f829dfdddde11e005f9ea))
* calculate full attention on the NPU ([#43](https://github.com/kindlingai/open-npu/issues/43)) ([06f8a40](https://github.com/kindlingai/open-npu/commit/06f8a4057397b0c2de0c305da3f8af9afe2b0e3b))
* do the hyper-connection step and the gated block in the resident kernel ([#35](https://github.com/kindlingai/open-npu/issues/35)) ([df54275](https://github.com/kindlingai/open-npu/commit/df5427503443a8b269cb73c29a7f9e15a2851054))
* run more than 8 rows and more than 127 experts ([#39](https://github.com/kindlingai/open-npu/issues/39)) ([edb79bf](https://github.com/kindlingai/open-npu/commit/edb79bf73ecbc8c307cbeab68652e1722fcd1b56))
* solve linear attention for a batch of rows on the NPU ([#42](https://github.com/kindlingai/open-npu/issues/42)) ([2c685dd](https://github.com/kindlingai/open-npu/commit/2c685dde701aa3d7f244a67a969970915959bc5e))
* **tinyc:** calculate 8 rows in the resident Qwen4 kernel ([#31](https://github.com/kindlingai/open-npu/issues/31)) ([1a6af7a](https://github.com/kindlingai/open-npu/commit/1a6af7aba1ca30ba4ac4653f31d34b638a91c0e9))
* **tinyc:** let a when be in another when ([#32](https://github.com/kindlingai/open-npu/issues/32)) ([ae81b5f](https://github.com/kindlingai/open-npu/commit/ae81b5f1ff1aae1b0d65ebfa2a92e0385554575b))


### Bug Fixes

* stop kernels from hanging in nested blocks and with many arguments ([#40](https://github.com/kindlingai/open-npu/issues/40)) ([9e608a6](https://github.com/kindlingai/open-npu/commit/9e608a65bcfaf0839a7ef015a136cc7a81f7cd26))


### Performance

* add the results of experts on the chip ([#38](https://github.com/kindlingai/open-npu/issues/38)) ([82da445](https://github.com/kindlingai/open-npu/commit/82da445b59f32afeced0fcdd55318562e619e41c))
* **tinyc:** do not write unit registers that have no effect ([#34](https://github.com/kindlingai/open-npu/issues/34)) ([b8c9357](https://github.com/kindlingai/open-npu/commit/b8c9357b2a79889fa8149fa1ffb0dbc579e19ebc))
* use fewer segments for the experts ([#45](https://github.com/kindlingai/open-npu/issues/45)) ([ad80ed3](https://github.com/kindlingai/open-npu/commit/ad80ed3ad56ff144a2bf63deeda104e319114216))
* use wider passes and larger attention segments ([#44](https://github.com/kindlingai/open-npu/issues/44)) ([ecf4bc0](https://github.com/kindlingai/open-npu/commit/ecf4bc077b8954be05f1ec47f4d64766e16a25fc))

## [0.2.2](https://github.com/kindlingai/open-npu/compare/v0.2.1...v0.2.2) (2026-12-29)


### Features

* a kernel for the low-rank mix of streams ([#24](https://github.com/kindlingai/open-npu/issues/24)) ([a55d214](https://github.com/kindlingai/open-npu/commit/a55d21447560a43a85a13c243a3f421e9a1de297))
* a language for kernels, with parameters ([#23](https://github.com/kindlingai/open-npu/issues/23)) ([42247c5](https://github.com/kindlingai/open-npu/commit/42247c52eb84e3834187b08b9fb687fbfbed2d67))
* assemble C2C programs and generate ring collectives ([#21](https://github.com/kindlingai/open-npu/issues/21)) ([fbcb14e](https://github.com/kindlingai/open-npu/commit/fbcb14ef3f1bd0f5d0bf2b236424b508e386d3d8))
* **npu-bench:** test compiler kernels on the device ([#19](https://github.com/kindlingai/open-npu/issues/19)) ([d0710f8](https://github.com/kindlingai/open-npu/commit/d0710f8a1ff6e1dbba369889865e5b39d1b0753f))
* calculate router scores in the mix of streams ([#26](https://github.com/kindlingai/open-npu/issues/26)) ([9b51140](https://github.com/kindlingai/open-npu/commit/9b511400dea738f0d057d2180b6b3e4f0762dd0d))
* kernels with microcode that is not compressed ([#28](https://github.com/kindlingai/open-npu/issues/28)) ([86005d6](https://github.com/kindlingai/open-npu/commit/86005d6577187c64324810f7221df54a514f2a59))
* repeat kernels that exchange data between cores ([#25](https://github.com/kindlingai/open-npu/issues/25)) ([e177e78](https://github.com/kindlingai/open-npu/commit/e177e784a2d0eb83b17067fb6dd46fafd704b642))
* resident kernels that run commands from the host ([#27](https://github.com/kindlingai/open-npu/issues/27)) ([e9b5d45](https://github.com/kindlingai/open-npu/commit/e9b5d45e1d60671d371b9f36690e75b673e9238e))
* SiLU, gated experts in one launch, and kernels that repeat ([#22](https://github.com/kindlingai/open-npu/issues/22)) ([bab499f](https://github.com/kindlingai/open-npu/commit/bab499f84fa131d631b9f40f39575af3446a14ac))


### Performance

* **npu-sim:** launch cost for each buffer of a kernel ([#30](https://github.com/kindlingai/open-npu/issues/30)) ([f54b25f](https://github.com/kindlingai/open-npu/commit/f54b25f25c4b61babae71da49eb31f0afe09a1af))
* use the load sizes that are fastest on the device ([#29](https://github.com/kindlingai/open-npu/issues/29)) ([6ef5d27](https://github.com/kindlingai/open-npu/commit/6ef5d27c0774764f8201642055cec22ce4fcb7de))

## [0.2.1](https://github.com/kindlingai/open-npu/compare/v0.2.0...v0.2.1) (2026-12-29)


### Bug Fixes

* use only matches that the hardware can decode ([#17](https://github.com/kindlingai/open-npu/issues/17)) ([306f699](https://github.com/kindlingai/open-npu/commit/306f69958367dbfc8fb3face9bcf870f4cfc5f9b))

## [0.2.0](https://github.com/kindlingai/open-npu/compare/v0.1.2...v0.2.0) (2026-12-29)


### ⚠ BREAKING CHANGES

* **npu-tinyc:** MatMul has a format field in place of scale, and Stage has a scales field.

### Features

* **npu-tinyc:** compile matmuls with any batch size and with group scales ([#13](https://github.com/kindlingai/open-npu/issues/13)) ([759672e](https://github.com/kindlingai/open-npu/commit/759672e44b581ae6232140a81c99fd2fe992170e))
* **npu-tinyc:** join matmuls in one kernel ([#9](https://github.com/kindlingai/open-npu/issues/9)) ([8add6ad](https://github.com/kindlingai/open-npu/commit/8add6ad031c0930ef98c31f44ee6f0351d205bf7))

## [0.1.2](https://github.com/kindlingai/open-npu/compare/v0.1.1...v0.1.2) (2026-12-29)


### Features

* rename the crates ([#8](https://github.com/kindlingai/open-npu/issues/8)) ([33394c2](https://github.com/kindlingai/open-npu/commit/33394c29209648ce1678bdde25c352bd0a4eecc0))

## [0.1.1](https://github.com/kindlingai/open-npu/compare/v0.1.0...v0.1.1) (2026-12-29)


### Features

* publish the crates to crates.io ([#6](https://github.com/kindlingai/open-npu/issues/6)) ([c06edd7](https://github.com/kindlingai/open-npu/commit/c06edd7d7bce51d347e90338dff786fd8cdff8ae))

## 0.1.0 (2026-12-29)


### Features

* add axmodel LZ77 patcher, npu-sim, npu-prof SVG profiler, and 36B AX_ENGINE_Init ([5e51a83](https://github.com/kindlingai/open-npu/commit/5e51a8387c9e6f4011e7b860e79d80c4d860d596))
* **npu-tinyc:** add an assembly format and generate table-coded matmuls ([#2](https://github.com/kindlingai/open-npu/issues/2)) ([96aeb35](https://github.com/kindlingai/open-npu/commit/96aeb35375ffe99d501d38ffd0692733c4f4dfb1))
* compile W4A8 matmuls and simulate kernel timing ([#1](https://github.com/kindlingai/open-npu/issues/1)) ([d1e9ae2](https://github.com/kindlingai/open-npu/commit/d1e9ae21587f7fb4a706cda7a94ec8d9e88d8da2))
* initial npu-tinyc assembler/patcher and npu-bench runtime harness ([2b4bf3e](https://github.com/kindlingai/open-npu/commit/2b4bf3e55e7a1401b9a83b3098472029f1379bdf))
