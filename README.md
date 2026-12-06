# C-Piscine

My solutions to the C Piscine at [42 school](https://42.fr).

![Language: C](https://img.shields.io/badge/language-C-00599C) ![License: MIT](https://img.shields.io/badge/license-MIT-green) ![42 School](https://img.shields.io/badge/42-school%20project-000000)

## What it is

The Piscine is the intensive selection bootcamp of 42: a month of daily C exercises (plus shell and weekend "rush" projects)
done without lectures, learning through peers and the subject PDFs. This repository holds my C exercise solutions.

## Contents

Everything is in the `C Piscine/` folder, one directory per module and one per exercise (for example `C Piscine/C03/ex04/ft_strstr.c`):

| Module | Topic |
| --- | --- |
| C00 | Basics: `ft_putchar`, printing alphabets and numbers, combinations |
| C01 | Pointers: `ft_swap`, `ft_div_mod`, `ft_putstr`, `ft_strlen`, int array reverse and sort |
| C02 | Strings: `ft_strcpy`, `ft_strncpy`, `ft_str_is_*`, case conversion, `ft_strcapitalize`, `ft_strlcpy`, `ft_putstr_non_printable` |
| C03 | More strings: `ft_strcmp`, `ft_strncmp`, `ft_strcat`, `ft_strncat`, `ft_strstr`, `ft_strlcat` |
| C04 | Basic functions: `ft_strlen`, `ft_putstr`, `ft_putnbr`, `ft_atoi` |
| C05 | Recursion and math: factorial, power, Fibonacci, `ft_sqrt`, primes |
| C06 | Program arguments: `ft_print_program_name`, `ft_print_params`, `ft_rev_params`, `ft_sort_params` |
| C07 | Memory allocation: `ft_strdup`, `ft_range`, `ft_ultimate_range`, `ft_strjoin` |
| Rush00 | First group rush: drawing rectangles (`rush00.c`, `rush01.c`, `rush02.c`) |

## Notes

- Each exercise is a single `.c` file written to the 42 Norm; there is no build system. Compile one with, for example,
  `cc -Wall -Wextra -Werror ft_strlen.c` together with your own `main` for testing.
- Rush00 ships its own `main.c` and `ft_putchar.c`.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2024-2026 Batuhan Kıskaç.
