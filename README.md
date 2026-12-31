![C++17](https://img.shields.io/badge/c%2B%2B-17-blue.svg)
[![License](https://img.shields.io/badge/license-MPLv2-blue.svg)][mpl2]

## Overview

A minimal implementation of a CSV parser in C++17.

Low memory footprint and ease of use are the main concerns.

- Single-threaded. No additional worker threads.
- Lazy evaluated. Tokenization is not performed until the row is read.
- Single header file. Just include `"pocket_csv.h"`.
- *Automatic* dialect guessing (delimiter, header...).
- Only standard C++17.

## Documentation

### Reading a file

```c++
#include "pocket_csv.h"
#include <fstream>

std::ifstream is("data.csv");

for (auto row : pocket_csv::parser(is))
  for (auto cell : row)
  {
    // do stuff with cells here
  }
```

### Specifying the CSV format

The parser has a decent guessing mechanism but, in some cases, it's preferable to specify the exact parameters of the CSV file.

```c++
#include "pocket_csv.h"
#include <fstream>

std::ifstream is("data.csv");

pocket_csv::dialect dialect;
dialect.delimiter  = '|';
dialect.trim_ws    = true;
dialect.has_header = pocket_csv::dialect::HAS_HEADER;    // or NO_HEADER
dialect.quoting    = pocket_csv::dialect::REMOVE_QUOTES; // or KEEP_QUOTES

for (auto row : pocket_csv::parser(is, dialect))
{
  // do stuff with rows here
}
```

Parameters can also be chained directly on the parser:

```c++
for (auto row : pocket_csv::parser(is).delimiter('|').trim_ws(true).skip_header())
{
  // do stuff with rows here
}
```

### Filtering rows

```c++
#include "pocket_csv.h"
#include <sstream>

auto filter = [](const auto &row) { return !row.empty() && row.front() != ""; };

std::istringstream is("a,b\n,c\nd,e");

for (auto row : pocket_csv::parser(is).filter_hook(filter))
{
  // do stuff with rows having a non-empty first element
}
```

### Previewing rows

Extract the header (if present) and up to `n` conforming data rows:

```c++
#include "pocket_csv.h"
#include <fstream>

std::ifstream is("data.csv");

// Preview the header/placeholder row plus up to 16 data rows (default)
auto preview = pocket_csv::head(is);
```

## License

[Mozilla Public License v2.0][mpl2] (also available in the accompanying `LICENSE` file).


[mpl2]: https://www.mozilla.org/MPL/2.0/
