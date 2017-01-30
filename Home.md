Welcome to the LSB-adapter wiki!

# ADAPTER SERVICE
Adapter service links an application to the outside world in terms of data. This layer extracts, fetches data from various different data sources - external APIs:
* PIXABAY API (Motivational picture): https://pixabay.com/
* EDAMAM API (Recipe):https://www.edamam.com/

## ENDPOINTS

### **GET/adapter/getPictureQuote**

**Description**

Gets a link from pixabay with a random image.
Tag: "frasi+citazioni", "jogging"

**Response example**

`{"preview_url":"https://cdn.pixabay.com/photo/2016/07/15/16/17/bricks-1519564_150.jpg", "web_format_url":"https://pixabay.com/get/e830b0062df2053ed95c4518b74d4f95e070e7d504b0154990f7c271aeebb7_640.jpg"}`

### **GET/adapter/getLunchRecipe**

**Description**

Gets a random recipe with all the info (ingredients, image, title of plats) from EDAMAM API. Research key used: "q=Pasta", "diet=balanced"

**Response example**

`{"label":"Bacon & Broccoli Pasta", "image":"https://www.edamam.com/web-img/b67/b67aa80e57fffe2bdfefede6835ac159.jpg", "url":"http://www.bbcgoodfood.com/recipes/2017/bacon-and-broccoli-pasta", "ingredients":"1 head broccoli , about 300g, cut into small florets; 5 tbsp pesto; 8 rashers smoked bacon , cut into large pieces; 500.0g pack shaped pasta (we used farfalle); Grated parmesan , to serve; "}`

### **GET/adapter/getDinnerRecipe**

**Description**

Gets a random recipe with all the info (ingredients, image, title of plats) from EDAMAM API. Research key used: 
"diet=low-carb"

**Response example**

`{"label":"Poached Egg with Sauteed Spinach for Two", "image":"https://www.edamam.com/web-img/322/3227e94ff866e9be45023b077fe56f7b.jpg", "url":"http://ruhlman.com/2011/02/egg-poaching/", "ingredients":"Salt and pepper; 2 large eggs; 1 pound baby spinach; 2 tablespoons butter; 1 shallot, minced; "}`

