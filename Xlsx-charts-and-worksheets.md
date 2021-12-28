Welcome to the office-chart wiki!

I created this project after searching for a free npm library for creating xlsx with multi worksheets with charts and couldn't find one.

to create and xlsx workbook:
```js
 const gen = new XlsxGenerator();
 await gen.createWorkbook();
```

to create worksheets:
```js
const sheet1 = await gen.createWorksheet("sheet1");
const sheet2 = await gen.createWorksheet("sheet2");
```

to create a chart, first enter the data to the sheet as table:
```js
const header = ["h", "b", "c", "d"];
const row1 = ["label1", 2, 3, 4];
const row2 = ["label2", 5, 6, 7];

await sheet2.addTable([header, row1, row2]);
```

than choose the range for your chart:
```js
const opt: IData = {
  title: {
    name: "testChart line",
    color: "8ab4f8",
    size: 5000,
  },
  range: "B1:D3",
  type: "line",
  rgbColors: ["8ab4f8", "ff7769"],
  labels: true, //table contains labels
  marker: {
    size: 4,
    shape: "square", //marker shapes, can be circle, diamond, star
  },
  lineWidth: 20000,
};

await sheet2.addChart(opt);
```

IData is an interface that contains: 
```js
export interface IData {
    type: 'line' | 'bar' | 'pie' | 'scatter';
    title: {
        name: string,
        color?: string,
        size?: number
    };
    range: string, // an example "A1:B4"
    rgbColors?: string[], //choose color for each dataset
    labels?: boolean, // true if your data contains labels
    marker?: {
        size?: number;
        shape?: string;
    },
    lineWidth?: number;
}

```