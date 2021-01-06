# Margins
See [using margins](https://github.com/plutext/docx4j-ImportXHTML/wiki/Using-Margins)

# Borders

Borders can be set for cells in a table.

## Collapse Borders
To collapse borders (i.e., a single line for adjacent cells), use border-collapse:
```
    table {
        border-collapse: collapse;
    }

    th, td {
        border: solid;
        border-width: 1px 1px;
    }
```

## Hide Borders
Visibility of borders can be controlled per cell using `border-style` and per side using `border-right-style` etc.
Example:
```
    <table>
        <tr>
            <td style="border-left-style: hidden; border-right-style: hidden;">1</td>
            <td style="border-left-style: hidden;">2</td>
            <td style="border-style: hidden;">3</td>
            <td style="border-bottom-style: hidden; border-right-style: hidden;">4</td>
        </tr>
    </table>
```
Note that, to hide the border between cells, **both** cells must hide them at the corresponding side.

# Column Width, Column Merge

Setting column width is supported using colgroup-element.
Furthermore, columns can be merged using colspan-attribute.

Example: 
```
    <table style="text-align: center;">
        <colgroup>
            <col style="width: 6cm;" />
            <col style="width: 3cm;" />
            <col style="width: 3cm;" />
            <col style="width: 1cm;" />
        </colgroup>
        <tr>
            <td>1</td>
            <td>2</td>
            <td>3</td>
            <td>4</td>
        </tr>
        <tr>
            <td colspan="2">1+2</td>
            <td>3</td>
            <td>4</td>
        </tr>
    </table>
```

# Nesting Tables

Nesting tables is supported. Example:

```
<table style="text-align: center;">
        <colgroup>
            <col style="width: 6cm;" />
            <col style="width: 3cm;" />
            <col style="width: 3cm;" />
            <col style="width: 1cm;" />
        </colgroup>
        <tr>
            <td>
                <table>
                    <tr>
                        <td>1</td>
                        <td>2</td>
                        <td>3</td>
                        <td>4</td>
                    </tr>
                    <tr>
                        <td colspan="2">1+2</td>
                        <td>3</td>
                        <td>4</td>
                    </tr>
                </table>
            </td>
            <td>2</td>
            <td>3</td>
            <td>4</td>
        </tr>
        <tr>
            <td colspan="2">
                <table style="text-align: left;">
                    <colgroup>
                        <col style="width: 2cm;" />
                        <col style="width: 2cm;" />
                        <col style="width: 1cm;" />
                    </colgroup>
                    <tr>
                        <td>1</td>
                        <td>2</td>
                        <td>3</td>
                        <td>4</td>
                    </tr>
                    <tr>
                        <td colspan="2">1+2</td>
                        <td>3</td>
                        <td>4</td>
                    </tr>
                </table>
            </td>
            <td>3</td>
            <td>4</td>
        </tr>
    </table>
```