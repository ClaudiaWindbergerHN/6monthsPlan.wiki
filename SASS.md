Before starting you will need the following command:

**sass main.scss main.css**


# Nesting Selectors
```sass
.parent {
  color:blue;
  .child {
    font-size: 12px;
  }
}
```
Equivalent CSS:
```css
.parent{
  color: blue;
}
.parent .child{
  font-size: 12px;
}
```
# NESTING Properties
```sass
.parent{
  font: {
    family: Roboto, sans-serif;
    size: 12px;
    decoration: none;
  } 
}
```

Equivalent CSS:
```css
.parent {
  font-family: Roboto, sans-serif;
  font-size: 12 px;
  font-decoration: none;
}
```

# Assign identifier to a value
(color, px, number, string, bolean)

At the top of the scss file:
```sass
$egg-white: rgba(255, 255, 255,0.3);
```

Reference as:
```sass
background-color: $egg-white;
```