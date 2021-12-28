After finishing the main features for Xlsx I decided to add pptx support for the project.

lets start by creating a new presentation file:
```js
const gen = new PptxGenetator();

await gen.createPresentation();
```

creating slides:
```js
const slide1 = await gen.createSlide();
const slide2 = await gen.createSlide();
```

add text to a slide: (all text types have the same properties options to manipulate)
```js
slide.addTitle('this is title', {
            x: '0', // text x location
            y: '0', // text y location
            cx: '4000000', // text width
            cy: '600000', // text height
            color: 'FF0000', //color
            size: 4000 // size
        });
        slide.addSubTitle('this is subtitle');
        slide.addText('this is text', {
            color: 'FF0000'
        });

        slide.addText('this is text 2', {
            x: '0',
            y: '0',
            size: 5000
        });

//to remove title/subtitle just write:
await slide2.addTitle(null); //remove title
await slide2.addSubTitle(null); //remove subtitle

```

you can add a table to a slide by using:
```js

const header = ["h", "b", "c", "d"];
const row1 = ["label1", 2, 3, 4];
const row2 = ["label2", 5, 6, 7];

 await slide2.addTable([header, row1, row2], {
            x: '1000', //x location 
            y: '1000', // y location
            colWidth: 1081250, // all columns widths
            rowHeight: 1059279 // all rows heights
        });

```
each slide will currently have one graphic element.

and charts:

```js

const opt: IPPTChartData = {
  title: {
    name: "testChart line",
    color: "8ab4f8",
    size: 3000,
  },
  type: "line",
  data: [header, row1, row2], // can also be:
  // [
  //       {
  //           name: 'lab1 test', //label
  //           values: [1, 2, 3, 4, 5], //yvalues
  //           labels: ['h', 'b', 'c', 'd', 'e'] //xvalue
  //       }, {
  //           name: 'lab2 test',
  //           values: [4, 5, 6, 7, 8],
  //           labels: ['h', 'b', 'c', 'd', 'e']
  //       }, {
  //           name: 'lab3 test',
  //           values: [9, 1, 2, 4, 10],
  //           labels: ['h', 'b', 'c', 'd', 'e']
  //       }
  //   ]
  rgbColors: ["8ab4f8", "ff7769"],
  lineWidth: 20000,
  marker: {
    shape: "circle",
    size: 4,
  },
  labels: true,
  location: {
                x: '1000',
                y: '1000'
            }
};

await slide2.addChart(opt);

```
