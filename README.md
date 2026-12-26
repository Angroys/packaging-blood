# packaging-blood: a port of the Python library packaging in Blood

packaging-blood is an independent port of part of the Python library [packaging](https://github.com/pypa/packaging) 26.4 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Python package versions and names. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Version`, `parse`, `canonicalize_version` and `canonicalize_name`

**Limits:** No specifiers such as `>=1.0`, no requirements, markers or tags. Versions over 4,000 characters are refused. Sorting compares a prepared key, as the original does. Plain versions and names are slower than in the original, because the call from Python costs more than the work.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/packaging-blood.git
cd packaging-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("packaging")
```

## Tests

4 tests in Blood, and 5415 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Parse and sort 1,000 mixed versions | 7.27 | 4.55 | 1.6 times faster |
| Parse and sort 1,000 plain versions such as 1.2.3 | 3.07 | 4.23 | 1.4 times slower |
| Normalize 1,000 names | 0.288 | 1.79 | 6.2 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can packaging-blood replace the Python library packaging?

Only for the part it covers: `Version`, `parse`, `canonicalize_version` and `canonicalize_name`. No specifiers such as `>=1.0`, no requirements, markers or tags. Versions over 4,000 characters are refused. Sorting compares a prepared key, as the original does. Plain versions and names are slower than in the original, because the call from Python costs more than the work. For input it does not cover it stops with an error. You build it yourself, and importing packaging still loads the original.

### Is packaging-blood faster than packaging?

In the main task (Parse and sort 1,000 mixed versions) this project measured 7.27 ms for the original and 4.55 ms for the Blood version, which is 1.6 times faster. 2 of the 3 measured tasks were slower.

### Does packaging-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0 OR BSD-2-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
