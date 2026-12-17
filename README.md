# Ex08 Event Registration Web Application
## Date: 17-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

### `globals.css`
```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Mountains of Christmas-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Mountains of Christmas-Regular";
  src: local("Mountains of Christmas-Regular");
}
```

### 1. Login Page (`Desktop - 1`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><img class="image" src="img/image-8.png" />
<img class="img" src="img/image-6.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<img class="rectangle-2" src="img/rectangle-2.svg" />
<img class="rectangle-3" src="img/rectangle-3.svg" />
<div class="text-wrapper" >LOGIN</div>
<div class="div" >USER ID :</div>
<div class="text-wrapper-2" >PASSWORD :</div>
<img class="image-2" src="img/image-4.png" />
<img class="image-3" src="img/image-7.png" />
<img class="image-4" src="img/image-10.png" />
<img class="image-5" src="img/image-11.png" />
<div class="text-wrapper-3" >SAVEETHA ENG CLG</div>
<img class="image-6" src="img/image-1.png" /></div>
</body>
</html>
```

#### `style.css`
```css
.desktop {
  background-color: #ff0000;
  width: 100%;
  min-width: 1980px;
  min-height: 1080px;
  position: relative;
}

.desktop .image {
  position: absolute;
  top: 631px;
  left: 0;
  width: 447px;
  height: 449px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .img {
  position: absolute;
  top: 430px;
  left: 1173px;
  width: 807px;
  height: 650px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .rectangle {
  position: absolute;
  top: 800px;
  left: 778px;
  width: 424px;
  height: 137px;
}

.desktop .rectangle-2 {
  position: absolute;
  top: 605px;
  left: 830px;
  width: 560px;
  height: 65px;
}

.desktop .rectangle-3 {
  position: absolute;
  top: 480px;
  left: 830px;
  width: 560px;
  height: 65px;
}

.desktop .text-wrapper {
  position: absolute;
  top: 805px;
  left: 861px;
  width: 258px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.desktop .div {
  position: absolute;
  top: 480px;
  left: 620px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 605px;
  left: 566px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-2 {
  position: absolute;
  top: 0;
  left: 0;
  width: 355px;
  height: 1080px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .image-3 {
  position: absolute;
  top: 0;
  left: 1467px;
  width: 513px;
  height: 1080px;
  aspect-ratio: 0.61;
}

.desktop .image-4 {
  position: absolute;
  top: 0;
  left: 76px;
  width: 371px;
  height: 477px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.desktop .image-5 {
  position: absolute;
  top: 0;
  left: 1104px;
  width: 876px;
  height: 610px;
  aspect-ratio: 1.78;
  object-fit: cover;
}

.desktop .text-wrapper-3 {
  position: absolute;
  top: 255px;
  left: 492px;
  width: 996px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-6 {
  position: absolute;
  top: 48px;
  left: 526px;
  width: 906px;
  height: 182px;
  aspect-ratio: 4.97;
}
```

### 2. Menu / Option to Register (`Desktop - 2`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><img class="image" src="img/image-8.png" />
<img class="img" src="img/image-6.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="text-wrapper" >REGISTER</div>
<div class="div" >1. CAROL SINGING</div>
<div class="text-wrapper-2" >2. GIFT EXCHANGE</div>
<div class="text-wrapper-3" >3. CHRISTMAS GAMES</div>
<img class="image-2" src="img/image-4.png" />
<img class="image-3" src="img/image-7.png" />
<img class="image-4" src="img/image-10.png" />
<img class="image-5" src="img/image-11.png" />
<div class="text-wrapper-4" >CHRISTMAS MENU</div>
<img class="image-6" src="img/image-1.png" /></div>
</body>
</html>
```

#### `style.css`
```css
.desktop {
  background-color: #ff0000;
  width: 100%;
  min-width: 1980px;
  min-height: 1080px;
  position: relative;
}

.desktop .image {
  position: absolute;
  top: 631px;
  left: 0;
  width: 447px;
  height: 449px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .img {
  position: absolute;
  top: 430px;
  left: 1173px;
  width: 807px;
  height: 650px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .rectangle {
  position: absolute;
  top: 800px;
  left: calc(50.00% - 225px);
  width: 450px;
  height: 130px;
}

.desktop .text-wrapper {
  position: absolute;
  top: 820px;
  left: calc(50.00% - 138px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 72px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  top: 440px;
  left: calc(50.00% - 162px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 535px;
  left: calc(50.00% - 171px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-3 {
  position: absolute;
  top: 630px;
  left: calc(50.00% - 207px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-2 {
  position: absolute;
  top: 0;
  left: 0;
  width: 355px;
  height: 1080px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .image-3 {
  position: absolute;
  top: 0;
  left: 1467px;
  width: 513px;
  height: 1080px;
  aspect-ratio: 0.61;
}

.desktop .image-4 {
  position: absolute;
  top: 0;
  left: 76px;
  width: 371px;
  height: 477px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.desktop .image-5 {
  position: absolute;
  top: 0;
  left: 1104px;
  width: 876px;
  height: 610px;
  aspect-ratio: 1.78;
  object-fit: cover;
}

.desktop .text-wrapper-4 {
  position: absolute;
  top: 250px;
  left: calc(50.00% - 376px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 100px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-6 {
  position: absolute;
  top: 48px;
  left: 526px;
  width: 906px;
  height: 182px;
  aspect-ratio: 4.97;
}
```

### 3. Registration Page (`Desktop - 3`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop">
      <img class="image" src="img/image-8.png" />
      <img class="img" src="img/image-6.png" />
      <img class="rectangle" src="img/rectangle-1.svg" />
      <img class="rectangle-2" src="img/rectangle-2.svg" />
      <img class="rectangle-3" src="img/rectangle-3.svg" />
      <img class="rectangle-4" src="img/rectangle-4.svg" />
      <div class="text-wrapper">SUBMIT</div>
      <div class="div">NAME :</div>
      <div class="text-wrapper-2">ROLL NO :</div>
      <div class="text-wrapper-3">EVENT :</div>
      <img class="image-2" src="img/image-4.png" />
      <img class="image-3" src="img/image-7.png" />
      <img class="image-4" src="img/image-10.png" />
      <img class="image-5" src="img/image-11.png" />
      <div class="text-wrapper-4">REGISTRATION</div>
      <img class="image-6" src="img/image-1.png" />
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop {
  background-color: #ff0000;
  width: 100%;
  min-width: 1980px;
  min-height: 1080px;
  position: relative;
}

.desktop .image {
  position: absolute;
  top: 631px;
  left: 0;
  width: 447px;
  height: 449px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .img {
  position: absolute;
  top: 430px;
  left: 1173px;
  width: 807px;
  height: 650px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .rectangle {
  position: absolute;
  top: 800px;
  left: 778px;
  width: 424px;
  height: 137px;
}

.desktop .rectangle-2 {
  position: absolute;
  top: 425px;
  left: 830px;
  width: 560px;
  height: 65px;
}

.desktop .rectangle-3 {
  position: absolute;
  top: 535px;
  left: 830px;
  width: 560px;
  height: 65px;
}

.desktop .rectangle-4 {
  position: absolute;
  top: 645px;
  left: 830px;
  width: 560px;
  height: 65px;
}

.desktop .text-wrapper {
  position: absolute;
  top: 815px;
  left: calc(50.00% - 123px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 80px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  top: 425px;
  left: 640px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 535px;
  left: 580px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-3 {
  position: absolute;
  top: 645px;
  left: 620px;
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-2 {
  position: absolute;
  top: 0;
  left: 0;
  width: 355px;
  height: 1080px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .image-3 {
  position: absolute;
  top: 0;
  left: 1467px;
  width: 513px;
  height: 1080px;
  aspect-ratio: 0.61;
}

.desktop .image-4 {
  position: absolute;
  top: 0;
  left: 76px;
  width: 371px;
  height: 477px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.desktop .image-5 {
  position: absolute;
  top: 0;
  left: 1104px;
  width: 876px;
  height: 610px;
  aspect-ratio: 1.78;
  object-fit: cover;
}

.desktop .text-wrapper-4 {
  position: absolute;
  top: 240px;
  left: calc(50.00% - 317px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 110px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-6 {
  position: absolute;
  top: 48px;
  left: 526px;
  width: 906px;
  height: 182px;
  aspect-ratio: 4.97;
}
```

### 4. Thank You Page (`Desktop - 4`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop">
      <img class="image" src="img/image-8.png" />
      <img class="img" src="img/image-6.png" />
      <img class="rectangle" src="img/rectangle-1.svg" />
      <div class="text-wrapper">HOME</div>
      <div class="div">MERRY CHRISTMAS</div>
      <img class="image-2" src="img/image-4.png" />
      <img class="image-3" src="img/image-7.png" />
      <img class="image-4" src="img/image-10.png" />
      <img class="image-5" src="img/image-11.png" />
      <div class="text-wrapper-2">THANK YOU !</div>
      <img class="image-6" src="img/image-1.png" />
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop {
  background-color: #ff0000;
  width: 100%;
  min-width: 1980px;
  min-height: 1080px;
  position: relative;
}

.desktop .image {
  position: absolute;
  top: 631px;
  left: 0;
  width: 447px;
  height: 449px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .img {
  position: absolute;
  top: 430px;
  left: 1173px;
  width: 807px;
  height: 650px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .rectangle {
  position: absolute;
  top: 800px;
  left: calc(50.00% - 212px);
  width: 424px;
  height: 137px;
}

.desktop .text-wrapper {
  position: absolute;
  top: 805px;
  left: calc(50.00% - 121px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  top: 560px;
  left: calc(50.00% - 259px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-2 {
  position: absolute;
  top: 0;
  left: 0;
  width: 355px;
  height: 1080px;
  aspect-ratio: 0.61;
  object-fit: cover;
}

.desktop .image-3 {
  position: absolute;
  top: 0;
  left: 1467px;
  width: 513px;
  height: 1080px;
  aspect-ratio: 0.61;
}

.desktop .image-4 {
  position: absolute;
  top: 0;
  left: 76px;
  width: 371px;
  height: 477px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.desktop .image-5 {
  position: absolute;
  top: 0;
  left: 1104px;
  width: 876px;
  height: 610px;
  aspect-ratio: 1.78;
  object-fit: cover;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 340px;
  left: calc(50.00% - 329px);
  font-family: "Mountains of Christmas-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .image-6 {
  position: absolute;
  top: 48px;
  left: 526px;
  width: 906px;
  height: 182px;
  aspect-ratio: 4.97;
}
```


## OUTPUT:

![alt text](<Screenshot (50).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
