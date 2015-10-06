# Overview
This is where I am collecting a list of issues, notes, and critiques of the Rust language in the course of translating the Google Brotli decoder from C.

## Implicit Integer Casts
Rust has a habit of complaining about incompatible types, even in cases where an automatic cast should be available. For example, adding a smaller integer to a larger one should always work, but doesn't.

     expected `u16`,
        found `u32`
    (expected u16,
        found u32) [E0308]
    src\decoder.rs:31             offs += table[offs].value + ((bits >> HUFFMAN_TABLE_BITS) & !((0xffffffff) << nbits ));
                                  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    src\decoder.rs:31:41: 31:99 help: run `rustc --explain E0308` to see a detailed explanation
    src\decoder.rs:31:21: 31:99 error: mismatched types:
