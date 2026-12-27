<img src="readme.png" width="180" alt="A Minecraft player drawn by nmsr-blood">

# nmsr-blood

Minecraft player pictures over HTTP: NickAcPT's [NMSR](https://github.com/NickAcPT/nmsr-rs) rewritten in Blood.

```sh
blood build --release
./nmsr
```

Open http://localhost:8080/fullbody/NickAc. On a Mac it draws on the GPU through Metal, elsewhere on the CPU.

To change a setting, copy `config.example.toml` to `config.toml`; the names mean the same as in [NMSR's own example](https://github.com/NickAcPT/nmsr-rs/blob/main/example.config.toml).

NMSR, ears-rs and the test skins are by NickAcPT and contributors, used under the [MIT licence](LICENSE).
