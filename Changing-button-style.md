**You can change the button style in:**<br/>
src - scss - components - _buttons.scss

**Change border radius**<br/>
If you want the menu buttons to have no rounded corners, add
`border-radius: 0;` to the class .btn-primary.
<br/>
The result is:
.btn-primary {
  background-color:$primary-color;
  border-color:$primary-color;
  border-radius: 0; 
  color: black
}