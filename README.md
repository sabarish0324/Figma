# Ex08 Event Registration Web Application
## Date:18-12-2026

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
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="frame" ></div>
<div class="text-wrapper" >REGISTER</div>
<div class="div-wrapper" ><div class="div" >LOGIN</div></div>
<div class="text-wrapper-2" >SPORTS DAY EVENT</div></div>
</body>
</html>

.android-compact {
  background-image: url(./img/android-compact-1.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 510px;
  min-height: 886px;
  position: relative;
}

.android-compact .frame {
  top: 618px;
  height: 81px;
  background: linear-gradient(
    0deg,
    rgba(50, 18, 17, 1) 0%,
    rgba(50, 18, 17, 1) 100%
  );
  position: absolute;
  left: 117px;
  width: 276px;
  opacity: 0.8;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 632px;
  left: 130px;
  width: 305px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #fffefe;
  font-size: 45px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div-wrapper {
  top: 516px;
  height: 78px;
  display: flex;
  background-color: #311110;
  position: absolute;
  left: 117px;
  width: 276px;
  opacity: 0.8;
}

.android-compact .div {
  margin-top: 9px;
  width: 221px;
  height: 60px;
  margin-left: 55px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ededed;
  font-size: 50px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 335px;
  left: 92px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >FULL NAME</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >GENDER</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >AGE</div>
<div class="text-wrapper-4" >MOBILE NUMBER</div>
<div class="text-wrapper-5" >DEPARTMENT</div>
<div class="text-wrapper-6" >EVENT TO REGISTER</div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-7" >REGISTER</div></div>
</body>
</html>

.android-compact {
  background-image: url(./img/android-compact-2.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 510px;
  min-height: 886px;
  position: relative;
}

.android-compact .rectangle {
  position: absolute;
  top: 33px;
  left: 57px;
  width: 398px;
  height: 41px;
  background-color: #ffbf00;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 38px;
  left: 83px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 107px;
  left: 48px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 136px;
  left: 48px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 210px;
  left: 51px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-3 {
  position: absolute;
  top: 239px;
  left: 48px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 313px;
  left: 57px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 420px;
  left: 48px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 530px;
  left: 51px;
  width: 169px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 648px;
  left: 48px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-4 {
  position: absolute;
  top: 342px;
  left: 48px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-5 {
  position: absolute;
  top: 449px;
  left: 48px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-6 {
  position: absolute;
  top: 566px;
  left: 51px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-7 {
  position: absolute;
  top: 678px;
  left: 48px;
  width: 394px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-8 {
  position: absolute;
  top: 792px;
  left: 151px;
  width: 179px;
  height: 50px;
  background-color: #ffbf00;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 802px;
  left: 174px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 26px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >SPORTS DAY EVENT</div>
<div class="div" >*CRICKET</div>
<div class="text-wrapper-2" >*VOLLEYBALL</div>
<div class="text-wrapper-3" >*100M</div>
<div class="text-wrapper-4" >*200M</div>
<div class="text-wrapper-5" >*400</div>
<div class="text-wrapper-6" >*400X100 RELAY</div></div>
</body>
</html>

```

## OUTPUT:


<img width="1917" height="975" alt="image" src="https://github.com/user-attachments/assets/1f5d4c59-09f8-4263-96be-bc6a90c2164a" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
