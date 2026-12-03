---
name: "json-to-excel"
description: "Convert a JSON response file (API output) into an Excel .xlsx with the JSON parsed into a plain table, nested fields expanded into columns. Use when the user sends a .json file and wants it as Excel."
---
 
# JSON response → Excel table
 
The user sends a file with a JSON response (usually .json, sometimes .txt). They want an .xlsx file back. The output should match what Excel's Power Query does with Data → Get Data → From File → From JSON, followed by To Table, expanding every Record/List column, Close & Load, and then **Table Design → Convert to Range**. That means:
 
- One row per item in the main array.
- Every nested field gets its own column. Top-level fields keep their plain names (no `Column1.` prefix). Nested object fields are named `parent.child`.
- Nested lists of objects are expanded to new rows, the same as Power Query's "Expand to New Rows".
- Lists of plain values (strings or numbers) go into one cell, joined with ", ".
- The result is a **plain range, not an Excel Table**. No table style, banded rows, filter buttons or colored fills. The only formatting is a bold header row and sensible column widths.
 
## Steps
 
1. Read the attached file. If it isn't valid JSON, tell the user what's wrong (with the line or character position from the error) and stop. Don't guess a fix. If the file is empty, say so.
2. Save the script below as `json_to_excel.py` in the working directory. Run `python3 json_to_excel.py <input> <output>.xlsx`. Name the output after the input file, so `response.json` becomes `response.xlsx`.
3. Check the result: open it with openpyxl and print the header and first few rows. Confirm that no cell still contains raw `{...}` or `[...]` that should have been expanded, and that `ws.tables` is empty (meaning no Excel Table object).
4. Send the .xlsx file with SendUserFile. Reply with one or two lines: the number of rows and columns, which array was used as the main table if the JSON had a wrapper like `{"data": [...]}`, and any extra sheets that were created.
 
## How the main table is chosen
 
- If the top level is an array, each item becomes a row.
- If the top level is an object, the script uses its largest array of objects (for example `data`, `items` or `results`) as the rows. If the object has no such array, the object itself becomes one row.
- If one row has more than one nested list of objects, the first list is expanded into new rows. Each additional list goes on its own sheet, with a `parent_row` column pointing to the row it belongs to on the Data sheet. This avoids multiplying rows.
- Lists of objects nested two or more levels deep inside an expanded item are not expanded further. If the user needs them, handle them case by case.
 
## Script
 
```python
import json, sys
from openpyxl import Workbook
from openpyxl.styles import Font
from openpyxl.utils import get_column_letter
 
src, out = sys.argv[1], sys.argv[2]
with open(src, encoding="utf-8-sig") as f:
    data = json.load(f)
 
def find_rows(d):
    if isinstance(d, list):
        return d
    if isinstance(d, dict):
        cands = [v for v in d.values() if isinstance(v, list) and v and all(isinstance(x, dict) for x in v)]
        if cands:
            return max(cands, key=len)
        return [d]
    return [{"value": d}]
 
def flatten(obj, prefix=""):
    flat, lists = {}, {}
    for k, v in obj.items():
        key = f"{prefix}{k}"
        if isinstance(v, dict):
            f2, l2 = flatten(v, key + ".")
            flat.update(f2); lists.update(l2)
        elif isinstance(v, list) and not v:
            continue
        elif isinstance(v, list):
            if all(isinstance(x, dict) for x in v):
                lists[key] = v
            else:
                flat[key] = ", ".join("" if x is None else (json.dumps(x, ensure_ascii=False) if isinstance(x, (dict, list)) else str(x)) for x in v)
        else:
            flat[key] = v
    return flat, lists
 
def expand(rows):
    out, extra = [], {}
    for r in rows:
        if not isinstance(r, dict):
            out.append({"value": r}); continue
        flat, lists = flatten(r)
        if not lists:
            out.append(flat); continue
        names = list(lists)
        main, rest = names[0], names[1:]
        for n in rest:
            for item in lists[n]:
                f2, _ = flatten(item)
                extra.setdefault(n, []).append({"parent_row": len(out) + 2, **f2})
        for item in lists[main]:
            f2, _ = flatten(item, main + ".")
            out.append({**flat, **f2})
    return out, extra
 
def write(ws, rows):
    cols = []
    for r in rows:
        for k in r:
            if k not in cols: cols.append(k)
    ws.append(cols)
    for c in ws[1]: c.font = Font(bold=True)
    for r in rows:
        ws.append([r.get(c) for c in cols])
    for i, c in enumerate(cols, 1):
        width = max([len(str(c))] + [len(str(r.get(c, ""))) for r in rows[:500]])
        ws.column_dimensions[get_column_letter(i)].width = min(max(10, width + 2), 60)
 
rows, extra = expand(find_rows(data))
wb = Workbook(); ws = wb.active; ws.title = "Data"
write(ws, rows)
for name, r in extra.items():
    write(wb.create_sheet(name[:31].replace("/", "_")), r)
wb.save(out)
print(f"{len(rows)} rows, {len(ws[1])} columns, extra sheets: {list(extra)}")
```
 
Install openpyxl if it's missing: `pip install openpyxl --break-system-packages`.
 
## Don'ts
 
- Don't create an Excel Table object (`ws.add_table`), and don't apply any table style or fill colors. The user wants the converted-to-range look.
- Don't change values. Keep numbers as numbers and keep IDs and zip codes exactly as they appear in the JSON. A string like "01001" stays a string, so the leading zero is kept.
- Don't paste the table contents into the chat. Send the file.
