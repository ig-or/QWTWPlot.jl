# Publishing `qwtw_jll` v4.0.0 & `QWTWPlot.jl` v2.0.0 to the Julia Registry

Both `qwtw` (`v4.0.0`) and `QWTWPlot.jl` (`v2.0.0`) are verified in GitHub Actions CI across **Linux**, **macOS**, and **Windows (MinGW UCRT64)**.

---

## Step 1: `qwtw_jll` v4.0.0 in `JuliaPackaging/Yggdrasil` (Completed)

- Merged in [`JuliaPackaging/Yggdrasil#15621`](https://github.com/JuliaPackaging/Yggdrasil/pull/15621) (`Q/qwtw/build_tarballs.jl`, synced in [`qwtw/julia/build_tarballs.jl`](https://github.com/ig-or/qwtw/blob/master/julia/build_tarballs.jl)) across all 14 platforms supported by `Qt6Base_jll`.
- Registered in `General` via [`JuliaRegistries/General#180296`](https://github.com/JuliaRegistries/General/pull/180296) as `qwtw_jll v4.0.0+0`.

---

## Step 2: Register `QWTWPlot.jl` v2.0.0

`Project.toml` in `QWTWPlot.jl` is configured for `v2.0.0` with `qwtw_jll = "4"` and `Qt6Base_jll = "6.10"`:

```toml
name = "QWTWPlot"
uuid = "193516b8-fe0d-4284-b46c-e203758f96c4"
version = "2.0.0"
authors = ["ig-or <19777752+ig-or@users.noreply.github.com> and contributors"]

[deps]
JSON3 = "0f8b85d8-7281-11e9-16c2-39a750bddbf1"
Libdl = "8f399da3-3557-5675-b5ff-fb832c97cbdb"
Printf = "de0858da-6303-5e67-8744-51eddeeeb8d7"
Qt6Base_jll = "c0090381-4147-56d7-9ebc-da0b1113ec56"
Random = "9a3f8284-a2c9-5f02-9a11-845980a1fd5c"
Sockets = "6462fe0b-24de-5631-8697-dd941f90decc"
qwtw_jll = "d5de49f9-40c9-5bd5-980e-f7e357ea5903"

[compat]
JSON3 = "1.1"
Qt6Base_jll = "6.10"
julia = "1.6"
qwtw_jll = "4"

[extras]
Test = "8dfed614-e22c-5e08-85e1-65c5234f0b40"

[targets]
test = ["Test"]
```

To publish `QWTWPlot v2.0.0` to `General`, open the latest commit on [`ig-or/QWTWPlot.jl`](https://github.com/ig-or/QWTWPlot.jl/commits/master) (or use the JuliaHub registration UI) and comment:

```text
@JuliaRegistrator register
```
