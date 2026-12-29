# Zarr storage and numeric types

- [Honor store_empty_chunks for whole and partial shard writes](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...9a33d3da5c0d7941ca97912d7c840ee7b23797ee) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...9a33d3da5c0d7941ca97912d7c840ee7b23797ee.patch)

A fill-only 4 × 4 array had the right values but no stored subchunks even with empty chunk storage enabled. I compared both the index and the data against zarr-python across 672 shard states. The default sparse behavior is unchanged.

## Other changes

Open a project to see individual diffs. Each patch link gives you the commits for that change. Some are alternatives or build on earlier work, as marked.

<details>
<summary>zarrs</summary>

- [Read the bitround name written by older zarrs versions](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...45916f235aa56b87d1a947068446745ecc4a575a) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...45916f235aa56b87d1a947068446745ecc4a575a.patch)
- [Reject zero keepbits when binding bitround to integers](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...d1d647592c569ed320c9545cdc6024e5c8eccca9) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...d1d647592c569ed320c9545cdc6024e5c8eccca9.patch)
- [Reject truncated zfp and zfpy chunks](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...e243a846c2de70a0242a1e0708d1dd7c9235afc6) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...e243a846c2de70a0242a1e0708d1dd7c9235afc6.patch)
- [Use array rank to calculate fixed-rate zfpy budgets](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...1a9a66189d8621f9e9ebbc0232b93126569bab55) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...1a9a66189d8621f9e9ebbc0232b93126569bab55.patch)
- [Include failing chunk coordinates in encoded read errors](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...8a2cdb75555df5a03e0f3f8c01fdc1a886b0952f) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...8a2cdb75555df5a03e0f3f8c01fdc1a886b0952f.patch)
- [Report incomplete directory listings and size checks](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...9d931c015581be590ab0a9fe4d0c584353ba43ba) · [patch](https://github.com/cheezeeerd/zarrs/compare/e29d4f3be09df11efd464b50fea57a867156ccea...9d931c015581be590ab0a9fe4d0c584353ba43ba.patch)

</details>

<details>
<summary>zarrs-python</summary>

- [Check vectorized output positions before writing chunks](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...d93f282e7b6208aa22d91aa1cc1adc752877b9b3) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...d93f282e7b6208aa22d91aa1cc1adc752877b9b3.patch)<br>
  Comparison for [issue 223](https://github.com/zarrs/zarrs-python/issues/223). The reporter offered to work on this.
- [Read into noncontiguous arrays and respect the requested dtype](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...9d1a5ef2b37d5ea54899fa42aa85aa1aac073843) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...9d1a5ef2b37d5ea54899fa42aa85aa1aac073843.patch)<br>
  Overlaps the one-shot iterator change on reads.
- [Enforce chunk and worker limits together](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...cd8117b91b9e08a2eb090d2a91132ff6e751cb08) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...cd8117b91b9e08a2eb090d2a91132ff6e751cb08.patch)
- [Report missing chunks without a second store read](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...9911aa92faf3f95b5f00182c5b3ce5faaebc2524) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...9911aa92faf3f95b5f00182c5b3ce5faaebc2524.patch)
- [Keep one-shot batches intact across reads and writes](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...f56428272b773335515d12a9651992e83c0548c9) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...f56428272b773335515d12a9651992e83c0548c9.patch)
- [Iterate pipeline codecs from the stored array metadata](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...cc12fedbc0545c3d3e66a562824dc2bcd7a2474e) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...cc12fedbc0545c3d3e66a562824dc2bcd7a2474e.patch)
- [Count only the shard files in the handle cache test](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...7ec21bb814f39fc2c535e3e74a4ad29ffb59fcb2) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...7ec21bb814f39fc2c535e3e74a4ad29ffb59fcb2.patch)
- [Reject inherited worker pools after fork](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...2aebaac7034366f4ad3688eb979eec191992f21d) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/dee05a082db3145e26b6943853ec63ebac23d29e...2aebaac7034366f4ad3688eb979eec191992f21d.patch)<br>
  Comparison only. The reporter also proposed a solution in [issue 195](https://github.com/zarrs/zarrs-python/issues/195).
- [Document atomic write configuration in worker processes](https://github.com/cheezeeerd/zarrs-python/compare/8690db1c6a828e2717966ad61a385f42507b1d38...adc94d55c9c731588903e03b06b1b4fb2dfc5b92) · [patch](https://github.com/cheezeeerd/zarrs-python/compare/8690db1c6a828e2717966ad61a385f42507b1d38...adc94d55c9c731588903e03b06b1b4fb2dfc5b92.patch)<br>
  Based on zarrs-python 225.

</details>

<details>
<summary>zarrs_tools</summary>

- [Honor the requested chunk layout when reencoding arrays](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...593a04abb8bfc7fbbb73fad549c07bb27c304ea6) · [patch](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...593a04abb8bfc7fbbb73fad549c07bb27c304ea6.patch)
- [Ignore padding outside the array in zarrs_validate](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...0f0b36d8c187d987857674309d536953f15d5cd2) · [patch](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...0f0b36d8c187d987857674309d536953f15d5cd2.patch)
- [Set a byte order when widening a single-byte array](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...dda358c6081a9ab9b3853f548c0e8b20505001b0) · [patch](https://github.com/cheezeeerd/zarrs_tools/compare/ba3ff731b1bd1c881cf42049760931728c191327...dda358c6081a9ab9b3853f548c0e8b20505001b0.patch)
- [Check converted chunks and completed incremental writes](https://github.com/cheezeeerd/zarrs_tools/compare/01a8c1fe7b35351a82bd6ab5b7a339552848a304...5156d296311b98ae7c2d6a13e5898c6a14803d40) · [patch](https://github.com/cheezeeerd/zarrs_tools/compare/01a8c1fe7b35351a82bd6ab5b7a339552848a304...5156d296311b98ae7c2d6a13e5898c6a14803d40.patch)<br>
  Based on zarrs_tools 49.
- [Convert Boolean masks and their fill values](https://github.com/cheezeeerd/zarrs_tools/compare/d15cd1e60e06db5ce1520cdbf1732a474aad2cf0...9e6e1e7a064ebea441b9c1266d584697ca3520ac) · [patch](https://github.com/cheezeeerd/zarrs_tools/compare/d15cd1e60e06db5ce1520cdbf1732a474aad2cf0...9e6e1e7a064ebea441b9c1266d584697ca3520ac.patch)<br>
  Follows the incremental write validation and byte order patches together.

</details>

<details>
<summary>zarrs_ffi</summary>

- [Return decoded subchunk dimensions after transposition](https://github.com/cheezeeerd/zarrs_ffi/compare/94f6fb9129777e2662e81fecd574b89fe4f2d9c4...1aaeb80575217b2998cd6fd3473a86f51644b12b) · [patch](https://github.com/cheezeeerd/zarrs_ffi/compare/94f6fb9129777e2662e81fecd574b89fe4f2d9c4...1aaeb80575217b2998cd6fd3473a86f51644b12b.patch)<br>
  3,328 reads matched 19,968 expected values across 32 arrays.
- [Build the C++ examples with C++17 and support paths with spaces](https://github.com/cheezeeerd/zarrs_ffi/compare/94f6fb9129777e2662e81fecd574b89fe4f2d9c4...511482c1697f10c2af709b5d0b459ff63451c44f) · [patch](https://github.com/cheezeeerd/zarrs_ffi/compare/94f6fb9129777e2662e81fecd574b89fe4f2d9c4...511482c1697f10c2af709b5d0b459ff63451c44f.patch)

</details>

<details>
<summary>zarrs_http</summary>

- [Keep URL path segments and base queries intact](https://github.com/cheezeeerd/zarrs_http/compare/8ca386e29417f76c0a0aa8d99f4ec03a7b330426...bc2738e68359d5274610856c9a05cd475f89a9c6) · [patch](https://github.com/cheezeeerd/zarrs_http/compare/8ca386e29417f76c0a0aa8d99f4ec03a7b330426...bc2738e68359d5274610856c9a05cd475f89a9c6.patch)

</details>

<details>
<summary>zarrs_zip</summary>

- [List a ZIP key only once after an overwrite](https://github.com/cheezeeerd/zarrs_zip/compare/9e38cf5b2870a0b5fae6c0e26c06d9b3e31630da...f99ad046760b634cbdc4c4c4606cf7d52798acde) · [patch](https://github.com/cheezeeerd/zarrs_zip/compare/9e38cf5b2870a0b5fae6c0e26c06d9b3e31630da...f99ad046760b634cbdc4c4c4606cf7d52798acde.patch)

</details>

<details>
<summary>zarrs_icechunk</summary>

- [Use the native Icechunk prefix size operation](https://github.com/cheezeeerd/zarrs_icechunk/compare/e74cabf24462a993909de1ceb53dcacf9c5175dc...2f68b4155a9122b0c0957325c9d25325066a0cc7) · [patch](https://github.com/cheezeeerd/zarrs_icechunk/compare/e74cabf24462a993909de1ceb53dcacf9c5175dc...2f68b4155a9122b0c0957325c9d25325066a0cc7.patch)<br>
  The read lock is held during the sum. Check concurrent writers before adopting.
- [Distinguish missing Icechunk keys from failed reads](https://github.com/cheezeeerd/zarrs_icechunk/compare/e74cabf24462a993909de1ceb53dcacf9c5175dc...f976f5adcf8f9e9ab47ef8e789491b055772c900) · [patch](https://github.com/cheezeeerd/zarrs_icechunk/compare/e74cabf24462a993909de1ceb53dcacf9c5175dc...f976f5adcf8f9e9ab47ef8e789491b055772c900.patch)

</details>

<details>
<summary>zarrs_opendal</summary>

- [Validate OpenDAL byte ranges before conversion](https://github.com/cheezeeerd/zarrs_opendal/compare/366060fac8bdb326c0b0bffc4baa70a2b7ef7ad1...0c7426f2a7ed99cc6acb2912d5533b86ef4be489) · [patch](https://github.com/cheezeeerd/zarrs_opendal/compare/366060fac8bdb326c0b0bffc4baa70a2b7ef7ad1...0c7426f2a7ed99cc6acb2912d5533b86ef4be489.patch)

</details>

<details>
<summary>zfp-rs</summary>

- [Reject incomplete headers before using the decoded dimensions](https://github.com/cheezeeerd/zfp-rs/compare/b2509dd23e874de2b749b10d03bf15b020a1d582...466359b60cfe97daa4220c4090c47c84c2787cd7) · [patch](https://github.com/cheezeeerd/zfp-rs/compare/b2509dd23e874de2b749b10d03bf15b020a1d582...466359b60cfe97daa4220c4090c47c84c2787cd7.patch)

</details>

<details>
<summary>ambisync</summary>

- [Keep feature gates on generated statements and marker blocks](https://github.com/cheezeeerd/ambisync/compare/741f43141e6ee379dddd479837f6178c9eff5aa3...dbeac0d8e82a70758662f4727de182905d01baf5) · [patch](https://github.com/cheezeeerd/ambisync/compare/741f43141e6ee379dddd479837f6178c9eff5aa3...dbeac0d8e82a70758662f4727de182905d01baf5.patch)
- [Apply exact type renames to generic paths](https://github.com/cheezeeerd/ambisync/compare/741f43141e6ee379dddd479837f6178c9eff5aa3...b998faed81c6a6feb82cf754775867cea320589f) · [patch](https://github.com/cheezeeerd/ambisync/compare/741f43141e6ee379dddd479837f6178c9eff5aa3...b998faed81c6a6feb82cf754775867cea320589f.patch)

</details>

<details>
<summary>microfloat</summary>

- [Order unsigned E8M0 scales and sum them without an extra term](https://github.com/cheezeeerd/microfloat/compare/8e765f59934ba2d94ea093277d5fb739b8d7ed17...5b15319a365ce53b3743b58a1d9e1d948716b420) · [patch](https://github.com/cheezeeerd/microfloat/compare/8e765f59934ba2d94ea093277d5fb739b8d7ed17...5b15319a365ce53b3743b58a1d9e1d948716b420.patch)
- [Compare and step sub-byte encodings by decoded value](https://github.com/cheezeeerd/microfloat/compare/8e765f59934ba2d94ea093277d5fb739b8d7ed17...018530d25bd4358c5a500ad2bc6413c1ed89044b) · [patch](https://github.com/cheezeeerd/microfloat/compare/8e765f59934ba2d94ea093277d5fb739b8d7ed17...018530d25bd4358c5a500ad2bc6413c1ed89044b.patch)<br>
  Alternative semantics for multiple raw encodings of the same value.

</details>

<details>
<summary>cowbytes</summary>

- [Retain the byte buffer if with_mut unwinds](https://github.com/cheezeeerd/cowbytes/compare/03cab0e0959fb88ac660f62b3b18c0981eb58f95...21a783378bda4e05c20ec49355a9eb22bc6893e1) · [patch](https://github.com/cheezeeerd/cowbytes/compare/03cab0e0959fb88ac660f62b3b18c0981eb58f95...21a783378bda4e05c20ec49355a9eb22bc6893e1.patch)

</details>

<details>
<summary>rayon_iter_concurrent_limit</summary>

- [Document where to place the concurrency limit](https://github.com/cheezeeerd/rayon_iter_concurrent_limit/compare/3672c8f0f4e97fb6f11ecfaa6f87ec3896ff25d8...bc287e573328c4496411100616094f764320c196) · [patch](https://github.com/cheezeeerd/rayon_iter_concurrent_limit/compare/3672c8f0f4e97fb6f11ecfaa6f87ec3896ff25d8...bc287e573328c4496411100616094f764320c196.patch)

</details>
