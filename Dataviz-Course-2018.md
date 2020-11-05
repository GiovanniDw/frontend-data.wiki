# Data Visualization Course 2018

- [Data Visualization Course 2018](#data-visualization-course-2018)
  - [Intro to Javascript 2018](#intro-to-javascript-2018)
  - [Inputs for Data Visualization](#inputs-for-data-visualization)
    - [Dataset Types](#dataset-types)
    - [Attribute Types](#attribute-types)
    - [Special Cases](#special-cases)
  - [Making a Bar Chart](#making-a-bar-chart)

## Intro to Javascript 2018

**Input**

`index.js`

```javascript
import { getCars } from './getCars';
import { generateReport } from './generateReport';

document.getElementById('message-element').textContent = 'Loading...';

getCars().then((cars) => {
	const message = generateReport(cars, 2000);
	document.getElementById('message-element').textContent = message;
});
```

`getCars.js`

```js
const carsJSON = `[
  {
    "year": 2000,
    "make": "Honda",
    "model": "Accord",
    "price": 2800
  },
  {
    "make": "Nissan",
    "model": "Leaf",
    "year": 2012,
    "price": 1800
  },
  {
    "make": "Ford",
    "model": "F150",
    "year": 2009,
    "price": 1950
  },
  {
    "make": "Chevrolet",
    "model": "Trailblazer",
    "year": 2009,
    "price": 1550
  },
  {
    "make": "Honda",
    "model": "Pilot",
    "year": 2003,
    "price": 2200
  }
]`;
const cars = JSON.parse(carsJSON);

export const getCars = () =>
	new Promise((resolve) => {
		setTimeout(() => resolve(cars), 2000);
	});
```

`generateReport.js`

```js
import { formatCar } from './formatCar';

export const generateReport = (cars, maxPrice) =>
	cars
		.filter((car) => car.price < maxPrice)
		.map(formatCar)
		.join('\n');
```

`formatCar.js`

```js
export const formatCar = (car) => {
	const { year, make, model, price } = car;

	return `${year} ${make} ${model}: $$${price}`;
};
```

**Output**

```text
2012 Nissan Leaf: $1800
2009 Ford F150: $1950
2009 Chevrolet Trailblazer: $1550
```

## Inputs for Data Visualization

### Dataset Types

![dataset-types](assets/dataviz-course-2018/dataset-types.png)

### Attribute Types

![attr-types](assets/dataviz-course-2018/attr-types.png)

### Special Cases

![Special Cases](assets/dataviz-course-2018/special-cases.png)

## Making a Bar Chart

