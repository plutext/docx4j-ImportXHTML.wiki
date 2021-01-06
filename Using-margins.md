Margins do not work on all elements and on all nestings.
Margins work best on divs.

For example to separate two tables vertically, put a div with `margin-bottom` **between** the tables:

```
    <table style="margin-bottom: 50mm;">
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
In contrast, putting the table inside the div-with-maring will not work. Similarly, setting the margin-bottom on the first table will not work.