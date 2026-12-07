# Plot My Degree 🎓🎉🧠

**Year created:** 2026

A reusable Python project that transforms university assessment results into a weighted bubble plot, revealing the academic performance behind each final unit mark.

Designed for anyone who wants to celebrate, explore or better understand their academic achievements through data visualisation.

![Final Plot](plot-my-degree-plot.png)

## Project Overview

University transcripts typically show final unit marks, but rarely capture the individual assessments, weightings and achievements that contributed to them.

Plot My Degree brings these elements together in a single visualisation, allowing users to explore their performance across units, assessment types, majors and specialisations.

**You don't need to know how to code to customise the visualisation once the Python environment is set up.** Simply populate the Excel template, update your personal information and run the notebook.

## Key Technical Highlights

- Multivariate data visualisation using Matplotlib.
- Weighted bubble plotting using proportional marker areas.
- Relational data integration using Pandas.
- Dynamic grouping of units by category.
- Configurable categorical ordering.
- Reusable, data-driven visualisation design.
- Separation of user configuration from plotting logic.

## Features

### Weighted Assessment Visualisation

Each assessment is represented by a bubble, encoding three variables simultaneously:

| Visual Element | Represents |
|---|---|
| Horizontal position | Assessment mark (%) |
| Bubble size | Assessment weighting |
| Bubble colour | Assessment type |
| Vertical position | University unit |
| Triangle | Final unit mark |
| Vertical dashed line | Overall degree grade |
| Vertical brackets | Unit categories |

### Personalisation

The visualisation can be customised for different degrees, universities and academic structures.

Users can specify their own:

- Name, degree and university.
- Overall degree grade.
- Unit categories, majors and specialisations.
- Preferred category order.
- Shortened unit names.
- Assessment types and weightings.

### Outputs

A personalised visualisation suitable for:

- Celebrating graduation and academic achievements.
- Sharing on LinkedIn or within a professional portfolio.
- Exploring individual academic strengths.
- Comparing performance across assessment types.
- Reflecting on performance across an entire degree.

## Dependencies

- Python 3
- Pandas
- Matplotlib
- OpenPyXL
- Jupyter Notebook

The notebook can be run using VS Code with the Python and Jupyter extensions installed.

## How to Run

### Step 1 — Download the project

1. Download this repository by selecting **Code → Download ZIP** at the top of the GitHub repository.  
2. Extract the folder to a location on your computer.


or alternatively, clone the repository using Git (via the terminal):
`git clone https://github.com/data-meets-daylight/plot-my-degree.git`

### Step 2 — Populate the Excel template

Open `data/degree_marks.xlsx` and replace the example data with your own university results.

The workbook separates unit information from individual assessment information.

**Unit information**

| Column | Description | Example |
|---|---|---|
| Unit_id | Unique unit identifier | 001 |
| Unit | Unit name | Machine Learning |
| Unit_type | Category, major or specialisation | Artificial Intelligence |
| Unit_mark | Final unit mark | 0.94 |

**Assessment information**

| Column | Description | Example |
|---|---|---|
| Unit_id | Matching unit identifier | 001 |
| Assessment_name | Name of the assessment | Assignment 1 |
| Assessment_type | Category of assessment | Project |
| Assessment_weight | Contribution to the final unit mark | 0.25 |
| Assessment_mark | Mark achieved | 0.952 |

Each unit should appear once in the unit information sheet, while multiple assessments can be recorded against the same unit identifier.  
**Important:** Enter marks and weightings as decimals (0.85), rather than whole numbers.

### Step 3 — Install the required Python libraries
1. Open the project folder in VS Code and open a terminal.  
2. Run following command:

`python -m pip install -r requirements.txt`

This will automatically install the libraries required to run the notebook (pandas, matplotlib, openpyxl, ipykernel)

If you are new to Python, ensure Python and the VS Code Python and Jupyter extensions are installed first.

### Step 4 — Personalise your visualisation

1. Open the Jupyter Notebook and locate the **User Configuration** section at the top.
2. Replace the example information with your own:

`student_name = "Your Name"`     
`degree_name = "Your Degree"`  
`university = "Your University"`  
`final_grade = 85.5`

You can also customise the order of your unit categories and shorten particularly long unit names.  
Your category names should match those entered in the Excel template.

### Step 5 — Generate your plot

Select **Run All** at the top of the notebook.  
Your personalised degree visualisation will appear beneath the plotting cell.

That's it!


## Important Notes for the User

- You do not need to have studied data science to use this project.
- Unit identifiers must match between the two Excel sheets.
- Assessment weightings should generally total 100% for each completed, graded unit.
- Units with no numerical final grade can have their final mark left blank.
- The overall degree grade is entered manually to accommodate different university grading and calculation policies.
- The visualisation assumes a percentage-based grading system.
- Keep the Excel column names unchanged, as these are used by the Python notebook.
- Long unit or category names may require minor layout adjustments.
- Personal academic results should only be shared publicly if you are comfortable doing so.

## Credits

Developed by Saf Flatters as a personal data science and visualisation project following the completion of a Bachelor of Data Science in 2026.

The project was inspired by a desire to celebrate the individual achievements, challenges and assessments that collectively contribute to a university degree.

## Connect with Me

- [LinkedIn — Saf Flatters](https://www.linkedin.com/in/safflatters/)
- [GitHub — Data Meets Daylight](https://github.com/data-meets-daylight)

If you create your own degree visualisation using this project, I'd love to see it!

## License and Usage

This project is intended for personal and educational use.

Users are encouraged to download, personalise and generate visualisations of their own academic results. Please acknowledge the original project when sharing or adapting it.

---

