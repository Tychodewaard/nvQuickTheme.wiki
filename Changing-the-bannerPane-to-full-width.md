NVquicksite has a bannerPane that is not full width. To enable that, you need to change the class in the default.ascx
`<div class="container bannerpane">`
<br/>should be changed to <br/>
`<div class="container-fluid bannerpane">`
<br/>
More info on https://getbootstrap.com/docs/3.3/css/