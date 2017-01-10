#GENERAL
Linking a CSS sheet
```html
<link href="/style.css" type="text/css" rel="stylesheet">
```
Rel describes the relationship between files

#CSS colours
##HSL Colours
New in CSS3. Set color between 0 and 360 (color wheel), saturation and whitness
```css
h1 {
  color: hsl(182, 20%, 50%);
}
```

##Colour transparency
Use rgba instead of rgb
```css
h1 {
  color: rgba(123, 88, 9, 0.5);
}
```
Fallback if browser doesn't support rgba:
```css
h1 {
  color: rgb(22, 34, 88);
  color: rgba(22, 34, 88, 0.4);
}
```
#CSS fonts

##Google fonts
```css
  <link href="https://fonts.googleapis.com/css?family=Raleway" type="text/css" rel="stylesheet" >
```
```html
h1 {
  font-family: Raleway, Georgia, serif;
}
```

##em
Ems are a relative unit of measurement. They change the size of text relative to the parent element's size of text
```css
p {
  font-size: 1.3em;
}
```

##%
The default size of text in web browsers is 16px. When percentages are used, they set the size of text relative to this default size. 
```css
p {
  font-size: 150%;
}
```

##Word spacing / letter spacing
```css
h1 {
  word-spacing: 0.3em;
}
```

#Specific targeting
All <p> with class breaking
```css
p.breaking {
  line-height: 1.3em;
}
```

