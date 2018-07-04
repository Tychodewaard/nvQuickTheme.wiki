If you want the navigation item in the topmenu to have another color when selected, you need to add a rule in the _nav.scss
<br/> to have the color like the secondary color, you need to add: 
`li.active > a {background:$secondary-color;}`

The total code will look like:<br/>
`/* Main Navigation */
.nav-main {
  justify-content:space-between;
  position:relative;
  li.active > a {background:$secondary-color;}`
<br/>
If you need to change the font color in the nav button, you add color. The code could look something like:<br/>
`/* Main Navigation */
.nav-main {
  justify-content:space-between;
  position:relative;
  li.active > a {background:$primary-color; color: white;}`