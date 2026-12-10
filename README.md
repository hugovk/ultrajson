# UltraJSON

[![PyPI version](https://img.shields.io/pypi/v/ujson.svg?logo=pypi&logoColor=FFE873)](https://pypi.org/project/ujson)
[![Supported Python versions](https://img.shields.io/pypi/pyversions/ujson.svg?logo=python&logoColor=FFE873)](https://pypi.org/project/ujson)
[![PyPI downloads](https://img.shields.io/pypi/dm/ujson.svg)](https://pypistats.org/packages/ujson)
[![GitHub Actions status](https://github.com/ultrajson/ultrajson/workflows/Test/badge.svg)](https://github.com/ultrajson/ultrajson/actions)
[![codecov](https://codecov.io/gh/ultrajson/ultrajson/branch/main/graph/badge.svg)](https://codecov.io/gh/ultrajson/ultrajson)
[![DOI](https://zenodo.org/badge/1418941.svg)](https://zenodo.org/badge/latestdoi/1418941)
[![Code style: Black](https://img.shields.io/badge/code%20style-Black-000000.svg)](https://github.com/psf/black)

UltraJSON is an ultra fast JSON encoder and decoder written in pure C with bindings for
Python.

Install with pip:

```sh
python -m pip install ujson
```

## Project status

> [!WARNING]
> UltraJSON's architecture is fundamentally ill-suited to making changes without
> risk of introducing new security vulnerabilities. As a result, this library
> has been put into a *maintenance-only* mode. Support for new Python versions
> will be added and critical bugs and security issues will still be
> fixed but all other changes will be rejected. Users are encouraged to migrate
> to [orjson](https://pypi.org/project/orjson/) which is both much faster and
> less likely to introduce a surprise buffer overflow vulnerability in the
> future.

## Usage

May be used as a drop in replacement for most other JSON parsers for Python:

```pycon
>>> import ujson
>>> ujson.dumps([{"key": "value"}, 81, True])
'[{"key":"value"},81,true]'
>>> ujson.loads("""[{"key": "value"}, 81, true]""")
[{'key': 'value'}, 81, True]
```

### Encoder options

#### encode_html_chars

Used to enable special encoding of "unsafe" HTML characters into safer Unicode
sequences. Default is `False`:

```pycon
>>> ujson.dumps("<script>John&Doe", encode_html_chars=True)
'"\\u003cscript\\u003eJohn\\u0026Doe"'
```

#### ensure_ascii

Limits output to ASCII and escapes all extended characters above 127. Default is `True`.
If your end format supports UTF-8, setting this option to false is highly recommended to
save space:

```pycon
>>> ujson.dumps("åäö")
'"\\u00e5\\u00e4\\u00f6"'
>>> ujson.dumps("åäö", ensure_ascii=False)
'"åäö"'
```

#### escape_forward_slashes

Controls whether forward slashes (`/`) are escaped. Default is `True`:

```pycon
>>> ujson.dumps("https://example.com")
'"https:\\/\\/example.com"'
>>> ujson.dumps("https://example.com", escape_forward_slashes=False)
'"https://example.com"'
```

#### indent

Controls whether indentation ("pretty output") is enabled. Default is `0` (disabled):

```pycon
>>> ujson.dumps({"foo": "bar"})
'{"foo":"bar"}'
>>> print(ujson.dumps({"foo": "bar"}, indent=4))
{
    "foo": "bar"
}
```

## Benchmarks

*UltraJSON* calls/sec compared to other popular JSON parsers with performance gain
specified below each.

### Test machine

Linux 7.0.0-1021-aws  #22-Ubuntu SMP PREEMPT Wed Dec  2 13:39:49 UTC 2026

### Versions

- CPython 3.15.2 (main, Oct 26 2026, 14:39:36) [GCC 15.2.0]
- ujson         : 5.10.1.dev193
- orjson        : 3.13.0
- pydantic_core : 2.50.5
- simplejson    : 4.3.0
- json          : 2.0.9

|                                                                               | ujson      | orjson     | pydantic_core | simplejson | json       |
|-------------------------------------------------------------------------------|-----------:|-----------:|--------------:|-----------:|-----------:|
| Array with 256 doubles                                                        |            |            |               |            |            |
| encode                                                                        |     37,239 |    267,420 |       130,910 |      9,324 |     10,002 |
| decode                                                                        |     50,044 |    132,558 |        96,121 |     20,477 |     21,661 |
| Array with 256 UTF-8 strings                                                  |            |            |               |            |            |
| encode                                                                        |      5,444 |    377,473 |        32,823 |      1,921 |      7,252 |
| decode                                                                        |      6,165 |      8,101 |         1,822 |      3,457 |      3,264 |
| Array with 256 strings                                                        |            |            |               |            |            |
| encode                                                                        |     79,561 |    866,119 |       123,662 |     41,666 |     65,074 |
| decode                                                                        |     59,648 |    117,315 |       109,426 |     72,958 |     58,876 |
| Medium complex object                                                         |            |            |               |            |            |
| encode                                                                        |     27,306 |    137,946 |        47,499 |      7,981 |     14,984 |
| decode                                                                        |     23,176 |     47,134 |        30,024 |     16,505 |     17,471 |
| Array with 256 True values                                                    |            |            |               |            |            |
| encode                                                                        |    362,843 |  1,636,309 |       496,833 |    148,682 |    195,920 |
| decode                                                                        |    413,268 |    893,433 |       487,904 |    228,504 |    306,090 |
| Array with 256 dict{string, int} pairs                                        |            |            |               |            |            |
| encode                                                                        |     34,396 |    255,407 |        58,899 |      6,358 |     23,936 |
| decode                                                                        |     27,717 |     39,539 |        33,706 |     17,775 |     19,378 |
| Dict with 256 arrays with 256 dict{string, int} pairs                         |            |            |               |            |            |
| encode                                                                        |        130 |        944 |           225 |         22 |         90 |
| decode                                                                        |         73 |         84 |            72 |         53 |         56 |
| Dict with 256 arrays with 256 dict{string, int} pairs, outputting sorted keys |            |            |               |            |            |
| encode                                                                        |         97 |            |               |         17 |         62 |
| Complex object                                                                |            |            |               |            |            |
| encode                                                                        |        827 |            |               |        596 |        862 |
| decode                                                                        |        800 |      1,065 |               |        545 |        495 |

Above metrics are in call/sec, larger is better.

## Multi-threading/Free-threading support

UltraJSON has no global state so using `ujson` functions between threads is
organically thread safe and will produce consistent results with or without
Python's global interpreter lock. What is is not supported nor safe is mutating
an object in one thread whilst it's simultaneously being serialised by `ujson`
in another. In such usage, all bugs are features.

Using callbacks such as the `default` option or classes with a `__json__()`
method to mutate inputs whilst they're being used by `ujson` is similarly
unsupported.

## Build options

For those with particular needs, such as Linux distribution packagers, several
build options are provided in the form of environment variables.

### Debugging symbols

#### UJSON_BUILD_NO_STRIP

By default, debugging symbols are stripped on Linux platforms. Setting this
environment variable with a value of `1` or `True` disables this behavior.

### Using an external or system copy of the double-conversion library

These two environment variables are typically used together, something like:

```sh
export UJSON_BUILD_DC_INCLUDES='/usr/include/double-conversion'
export UJSON_BUILD_DC_LIBS='-ldouble-conversion'
```

Users planning to link against an external shared library should be aware of
the ABI-compatibility requirements this introduces when upgrading system
libraries or copying compiled wheels to other machines.

#### UJSON_BUILD_DC_INCLUDES

One or more directories, delimited by `os.pathsep` (same as the `PATH`
environment variable), in which to look for `double-conversion` header files;
the default is to use the bundled copy.

#### UJSON_BUILD_DC_LIBS

Compiler flags needed to link the `double-conversion` library; the default
is to use the bundled copy.
