# bom-placement-checker-examples
Example BOM and pick-and-place CSV files for the JKRGLO checker.
# BOM and Pick-and-Place Checker Examples

These two illustrative CSV files show how to compare a PCB bill of materials
with its pick-and-place file before assembly.

## Try the example

1. Download [example-bom.csv](./example-bom.csv) and
   [example-placement.csv](./example-placement.csv).
2. Open the [free JKRGLO BOM and Pick-and-Place Checker](https://jkrglo.com/bom-placement-checker/).
3. Select both files and click **Compare files**.

## Expected results

| Reference | What the checker flags |
| --- | --- |
| C1 | Appears twice in the placement file |
| J1 | Marked Do Not Populate (DNP) in the BOM and still present in the placement file |
| D1 | Appears only in the BOM |
| Q7 | Appears only in the placement file |

The files are synthetic examples. The findings are for review and do not
determine whether an assembly is ready for production.
