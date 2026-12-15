# compress_json

The missing Python utility to read and write compressed JSONs.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview

The library is loosely based on the [compress_pickle](https://github.com/lucianopaz/compress_pickle) library.

The compression modes, detected automatically by the file name, are **gzip**, **bz2**, and **lzma** (or **xz**). The exception is **zip**, which seems difficult to integrate into the JSON pipeline.

## Installation

As usual, just download it using pip:

```shell
pip install compress_json
```

## Usage

The library is extremely easy to use:

```python
import compress_json

D = {
    "A": {
        "B": "C"
    }
}
compress_json.dump(D, "filepath.json.gz")   # for a gzip file
compress_json.dump(D, "filepath.json.bz")   # for a bz2 file
compress_json.dump(D, "filepath.json.lzma") # for a lzma file
compress_json.dump(D, "filepath.json.xz") # for a lzma file

D1 = compress_json.load("filepath.json.gz")   # for loading a gzip file
D2 = compress_json.load("filepath.json.bz")   # for loading a bz2 file
D3 = compress_json.load("filepath.json.lzma") # for loading a lzma file
D3 = compress_json.load("filepath.json.xz") # for loading a lzma file
```

### Custom extensions

If you have to load or dump a JSON object with a custom extension, specify the compression mode by passing the `compression` parameter to the `load` and `dump` methods:

```python
import compress_json

D = {
    "A": {
        "B": "C"
    }
}

compress_json.dump(D, "filepath.custom_extension1", compression="gzip")   # for a gzip file
compress_json.dump(D, "filepath.custom_extension2", compression="bz2")   # for a bz2 file
compress_json.dump(D, "filepath.custom_extension3", compression="lzma") # for a lzma file

D1 = compress_json.load("filepath.custom_extension1", compression="gzip")   # for loading a gzip file
D2 = compress_json.load("filepath.custom_extension2", compression="bz2")   # for loading a bz2 file
D3 = compress_json.load("filepath.custom_extension3", compression="lzma") # for loading a lzma file

assert D == D1 == D2 == D3
```

### Local loading and dumping

Besides the usual `load` and `dump`, the library provides `local_load` and `local_dump`. They load and dump files in the same directory as the code calling them, by using the call stack. This can be useful, especially when loading files within packages.

```python
import compress_json

D = {
    "A": {
        "B": "C"
    }
}
compress_json.local_dump(D, "filepath.json.gz")   # for a gzip file
compress_json.local_dump(D, "filepath.json.bz")   # for a bz2 file
compress_json.local_dump(D, "filepath.json.lzma") # for a lzma file

D1 = compress_json.local_load("filepath.json.gz")   # for loading a gzip file
D2 = compress_json.local_load("filepath.json.bz")   # for loading a bz2 file
D3 = compress_json.local_load("filepath.json.lzma") # for loading a lzma file

assert D == D1 == D2 == D3
```

### Loading with RAM cache

If you need to load a compressed JSON file many times, you can cache it in RAM:

```python
import compress_json

# The first time you load the file, it will be cached in RAM
D1 = compress_json.load(
    "filepath.json.gz",
    use_cache=True
)

# The second time you load the file, it will be loaded from the cache
D2 = compress_json.local_load(
    "filepath.json.gz",
    use_cache=True
)

assert D1 == D2
```

### Advanced usage

You can pass parameters to either the chosen compression mode or the JSON library.

With `json_kwargs`, you can specify any kwargs to forward to the JSON library method. You can list them for your Python version by running `help(json.dump)` and `help(json.load)`.

With `compression_kwargs`, you can specify any parameter to forward to the compression library you use, whether `lzma`, `gzip`, or `bz2`. The available parameters depend on your installed version. List them by running `help(lzma.open)`, `help(gzip.open)`, or `help(bz2.open)`.

```python
import compress_json

D = {
    "A": {
        "B": "C"
    }
}
compress_json.dump(
    D, "filepath.json.gz",
    compression_kwargs={
        "compresslevel": 9 # The kwargs for gzip
    },
    json_kwargs={
        "indent": 4 # The kwargs for json
    }
)

D4 = compress_json.load(
    "filepath.json.gz",
    compression_kwargs={ 
        "compresslevel": 9 # The kwargs for gzip
    },
    json_kwargs={} # The kwargs for json
)

assert D == D4
```

## Contributing

### Building

Run `uv build` to create the source distribution and wheel.

### Releasing

Set a new version in `compress_json/__version__.py` and publish a GitHub release with a matching tag, optionally prefixed with `v`. The `publish.yml` workflow tests, builds, and publishes the source distribution and wheel through the `pypi` environment using PyPI Trusted Publishing.

## License

The library is released under the MIT license. See [LICENSE](LICENSE).
