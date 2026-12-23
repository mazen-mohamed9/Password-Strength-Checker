# Password Strength Checker (C & x86-64 Assembly)

A Password Strength Checker project developed for **Computer Architecture & Organization (C-CS214)** at **Egypt University of Informatics (EUI)**. The project implements password evaluation logic in C alongside its corresponding x86-64 Assembly output, detailed register-tracing flowcharts, a project presentation, and a compiler optimization comparison bonus (`-Og` vs `-O2`).

---

## Project Structure

```text
Project_25-100778/
├── bonus/
│   ├── main_O2.s                # x86-64 assembly compiled with -O2 optimization
│   └── main_Og.s                # x86-64 assembly compiled with -Og optimization
├── trace flow charts/
│   ├── 1_main.png               # Trace flowchart for main
│   ├── 2_get_type_mask.png      # Trace flowchart for get_type_mask
│   ├── 3_char_class.png         # Trace flowchart for char_class
│   ├── 4_calculate_score.png    # Trace flowchart for calculate_score
│   ├── 5_get_rating.png         # Trace flowchart for get_rating
│   └── 6_print_tips.png         # Trace flowchart for print_tips
├── main.c                       # C source code for the Password Strength Checker
├── main.s                       # Generated x86-64 assembly (GCC/GAS)
└── Presentation.pptx            # Project presentation slides
