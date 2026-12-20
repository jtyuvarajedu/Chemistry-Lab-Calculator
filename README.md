# Chemistry Lab Calculator

An English and Tamil calculator for chemistry students. It shows the expression behind each result and works offline after you download the HTML file.

## Try it

Download the raw file named `index.html` and open it in a modern browser. No package installation, account or API key is required. Select a calculation, edit an input and check the result below or next to it. Use **Load example** to restore the sample or **Clear** for blank fields. Select **தமிழ்** to change languages.

## Check the examples

| Tool | Inputs | Expected result |
| --- | --- | --- |
| Molarity | 5.844 g solute, 58.44 g/mol, 500 mL final volume | 0.2 mol/L |
| Dilution | 1 mol/L stock, 0.1 mol/L target, 100 mL final volume | 10 mL stock |
| Molar mass | H2O | 18.015 g/mol |
| Normality | 0.25 mol/L, 2 eq/mol | 0.5 N |
| Percent | 5 g solute in 250 mL of solution | 2% w/v |
| PPM | 3 mg solute in 1.5 kg of solution | 2 ppm by mass |

Try changing the first example's volume to 250 mL. The answer should double to 0.4 mol/L. A zero volume should give an error. Try Ca(OH)2 and CuSO4·5H2O to check grouped formulas and hydrates.

## Scope and limitations

- Use final solution volume for concentration and dilution. For dilution the amount of solute stays constant.
- Normality depends on the chemical reaction. Supply the correct equivalence factor for the reaction under study.
- The percentage tool uses grams per 100 mL. PPM is mg/kg and does not assume that one litre weighs one kilogram.
- Formulas are case-sensitive. Use a middle dot (·) for hydrates. The parser supports parentheses, square brackets and integer subscripts. It does not check chemical plausibility or support individual isotopes, charge notation or elements without a standard atomic weight. Enter up to 120 characters and a maximum of one million atoms per element.
- Numeric inputs accept decimal points and scientific notation. Positive inputs range from 1e-30 to 1e30. Calculations use unrounded inputs and display up to seven significant digits. Round according to the precision of your data.
- This is an educational calculator. Check results independently before using them for laboratory work. It has not been validated for regulated procedures.

## Contribute a test or a fix

Use the repository's **Issues** tab to describe the calculation, inputs and units, expected answer and actual answer. Keep confidential records out of reports. If you propose a change to the code, test the examples in both languages and include an extra check for the change.

## References

- [OpenStax Chemistry 2e, key equations for composition and concentration](https://openstax.org/books/chemistry-2e/pages/3-key-equations)
- [David Harvey, Normality, Chemistry LibreTexts](https://chem.libretexts.org/Courses/BethuneCookman_University/B-CU%3A_CH-345_Quantitative_Analysis/Book%3A_Analytical_Chemistry_2.1_%28Harvey%29/16%3A_Appendix/16.01%3A_Normality)
- [CIAAW, Abridged Standard Atomic Weights 2024](https://www.ciaaw.org/abridged-atomic-weights.htm)
