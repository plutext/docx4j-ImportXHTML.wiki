Margins do not work on all elements and all nestings.

- margin-bottom works on divs
- maring-left woks on divs, tables

To separate two tables vertically, put a div with `margin-bottom` **between** the tables:

```
    <table style="margin-left: 30mm;">
        <tbody>
            <tr>
                <td>Table1Cell1</td>
                <td>Table1Cell2</td>
                <td>Table1Cell3</td>
            </tr>
        </tbody>
    </table>

    <div style="margin-bottom: 50mm">
    </div>

    <table>
        <tbody>
            <tr>
                <td>Table2Cell1</td>
                <td>Table2Cell2</td>
                <td>Table2Cell3</td>
            </tr>
        </tbody>
    </table>
```
In contrast, putting the first table inside the div-with-maring will not work. Similarly, setting the margin-bottom on the first table will not work.