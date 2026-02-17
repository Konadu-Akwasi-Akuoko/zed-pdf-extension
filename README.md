# zed-pdf-extension

A Zed editor extension for viewing PDF files.

## Development

This extension is built with Rust and compiled to WebAssembly for use in [Zed](https://zed.dev/).

### Prerequisites

- [Rust](https://rustup.rs/)
- [Zed](https://zed.dev/)

### Building

```sh
cargo build --target wasm32-wasip1 --release
```

## License

MIT
