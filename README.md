# -install_tensorflow_datasets.py
npm install vega-datasets 

 

import data from 'vega-datasets'; 

const cars = await data'cars.json'; // equivalent to // const cars = await (await fetch(data['cars.json'].url)).json(); 

console.log(cars); 

{ 

  "data": { 

    "url": "https://cdn.jsdelivr.net/npm/vega-datasets@latest/data/cars.json" 

  }, 

  "mark": "point", 

  "encoding": { 

    "x": {"field": "Horsepower", "type": "quantitative"}, 

    "y": {"field": "Miles_per_Gallon", "type": "quantitative"} 

  } 

} 

npm install 

npm run release
