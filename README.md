# rix/csv

A lightweight header-only C++20 library for CSV processing.

[Website](https://rixcpp.org) ·
[Registry](https://registry.vixcpp.com) ·
[GitHub](https://github.com/rixcpp/csv)

`rix/csv` provides a simple API for parsing, writing, transforming,
and inspecting CSV data directly from C++.

It supports configurable CSV formats, file and stream operations,
column selection, row filtering, dialect detection, and streaming parsing.

Developed as part of the Rix ecosystem by [Softadastra](https://softadastra.com)
and distributed through the Vix package registry.

## Features

- Header-only C++20 library
- CSV parsing and serialization
- Configurable separators and quoting
- File and stream operations
- Header-based column access
- Row filtering and field transformation
- Column selection and extraction
- CSV dialect detection
- Streaming parser
- Native Vix integration

## Installation

```bash
vix add rixcpp/csv
```

## Basic usage

```cpp
#include <rix/csv.hpp>
#include <iostream>
#include <string>

int main()
{
  const std::string input =
      "name,language\n"
      "Ada,C++\n"
      "Gaspard,Vix\n";

  const rix::csv::Table table = rix::csv::parse(input);

  std::cout << "rows: " << table.size() << '\n';

  for (const auto &row : table)
  {
    for (std::size_t i = 0; i < row.size(); ++i)
    {
      if (i > 0)
      {
        std::cout << ' ';
      }

      std::cout << row[i];
    }

    std::cout << '\n';
  }

  return 0;
}
```

Output:

```txt
rows: 3
name language
Ada C++
Gaspard Vix
```

## Parse CSV

```cpp
const std::string input =
    "name,language\n"
    "Ada,C++\n";

const rix::csv::Table table = rix::csv::parse(input);
```

A table is represented as:

```cpp
using Row = std::vector<std::string>;
using Table = std::vector<Row>;
```

So this CSV:

```txt
name,language
Ada,C++
```

becomes:

```cpp
{
  {"name", "language"},
  {"Ada", "C++"}
}
```

## Write CSV

```cpp
const rix::csv::Table table = {
    {"name", "language"},
    {"Ada", "C++"},
    {"Gaspard", "Vix"},
};

const std::string output = rix::csv::write(table);
```

Output:

```txt
name,language
Ada,C++
Gaspard,Vix
```

## Write a single row

```cpp
const rix::csv::Row row = {"Ada", "C++", "expert"};

const std::string line = rix::csv::write_row(row);
```

Output:

```txt
Ada,C++,expert
```

## Parsing options

```cpp
rix::csv::Options options{};
options.skip_empty_lines = true;
options.trim_whitespace = true;

const auto table = rix::csv::parse(input, options);
```

Available options include:

```cpp
options.separator = ',';
options.quote_char = '"';
options.trim_whitespace = false;
options.skip_empty_lines = false;
options.skip_comments = false;
options.comment_char = '#';
options.max_field_size = 0;
options.max_fields_per_row = 0;
```

You can also transform fields while parsing:

```cpp
rix::csv::Options options{};

options.field_transformer = [](std::string &field)
{
  for (char &ch : field)
  {
    ch = static_cast<char>(std::toupper(static_cast<unsigned char>(ch)));
  }
};

const auto table = rix::csv::parse(input, options);
```

And filter rows:

```cpp
rix::csv::Options options{};

options.row_filter = [](const rix::csv::Row &row)
{
  return row.size() == 2;
};

const auto table = rix::csv::parse(input, options);
```

## Writing options

```cpp
rix::csv::WriteOptions options{};
options.separator = ';';
options.line_ending = "\r\n";
options.always_quote = true;

const std::string output = rix::csv::write(table, options);
```

Available write options include:

```cpp
options.separator = ',';
options.quote_char = '"';
options.line_ending = "\n";
options.always_quote = false;
options.trim_before_write = false;
```

## Load and save files

```cpp
const rix::csv::Table table = rix::csv::load("data.csv");

rix::csv::save("output.csv", table);
```

## Stream support

Parse from an input stream:

```cpp
std::ifstream file("data.csv", std::ios::binary);

const rix::csv::Table table = rix::csv::parse(file);
```

Write to an output stream:

```cpp
std::ofstream file("output.csv", std::ios::binary);

rix::csv::write_to(file, table);
```

## Dict-style reading

The first row can be treated as a header.

```cpp
const auto table = rix::csv::parse(
    "name,language\n"
    "Ada,C++\n"
    "Gaspard,Vix\n");

rix::csv::DictReader reader{table};

for (const rix::csv::RowView row : reader)
{
  std::cout << row["name"] << " uses " << row["language"] << '\n';
}
```

Output:

```txt
Ada uses C++
Gaspard uses Vix
```

## Select columns

```cpp
const auto selected = rix::csv::select_columns(table, {"name"});
```

## Read a column

```cpp
const std::vector<std::string> names = rix::csv::column(table, "name");
```

## Filter rows

```cpp
const auto filtered = rix::csv::filter_rows(
    table,
    [](const rix::csv::Row &row)
    {
      return row.size() >= 2 && row[1] == "C++";
    });
```

## Transform fields

```cpp
const auto transformed = rix::csv::transform_fields(
    table,
    [](std::string &field)
    {
      field = "[" + field + "]";
    });
```

## Describe a table

```cpp
std::cout << rix::csv::describe(table);
```

Example output:

```txt
csv::Table: 3 row(s), 2 column(s)
  [header]  "name" | "language"
  [1]       "Ada" | "C++"
  [2]       "Gaspard" | "Vix"
```

## Dialect detection

```cpp
const auto dialect = rix::csv::sniff(sample);

rix::csv::Options options{};
options.separator = dialect.separator;

const auto table = rix::csv::parse(full_text, options);
```

## Streaming parser

Use `StreamingParser` when you want to process rows without storing the full table in memory.

```cpp
std::size_t count = 0;

rix::csv::StreamingParser parser{
    [&](const rix::csv::Row &row)
    {
      ++count;
    }};

parser.parse(input);

std::cout << "rows: " << count << '\n';
```

## Version

```cpp
std::cout << rix::csv::version() << '\n';
```

## Design

`rix/csv` is a header-only C++20 library built around a simple
data model.

```cpp
rix::csv::Row
rix::csv::Table
```

The library exposes functions for common CSV operations without
requiring a separate compiled library.

```cpp
rix::csv::parse(...)
rix::csv::write(...)
rix::csv::write_row(...)
rix::csv::load(...)
rix::csv::save(...)
```

Applications can use the library independently of the Rix web framework.

## Build

The project uses the native Vix build engine.

```bash
vix build
```

No CMake configuration is required.

### Release build

```bash
vix build -r
```

## Run example

```bash
vix run rix_csv_basic
```

## Tests

```bash
vix test
```

## Repository layout

```text
csv/
├── include/
│   └── rix/
│       └── csv.hpp
├── examples/
│   └── basic.cpp
├── tests/
│   └── csv_tests.cpp
├── vix.toml
├── vix.package.toml
├── README.md
└── LICENSE
```

## Ecosystem

`rix/csv` is part of the Rix ecosystem, a collection of native C++
libraries developed by Softadastra for building efficient applications.

- [Rix](https://rixcpp.org): Native C++ application framework and libraries.
- [Vix.cpp](https://vixcpp.com): A C++ programming platform for native software development.
- [Vix Registry](https://registry.vixcpp.com): Package discovery and distribution.
- [Softadastra](https://softadastra.com): The company behind Rix and Vix.cpp.

## Documentation

Examples and usage instructions are currently available in this repository.

Dedicated documentation will be available on the
[Rix website](https://rixcpp.org).

## Contributing

Bug reports, feature requests, and contributions are welcome through
the [GitHub repository](https://github.com/rixcpp/csv).

## License

MIT. See [LICENSE](LICENSE) for details.
