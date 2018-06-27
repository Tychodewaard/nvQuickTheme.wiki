If you want to remove the spacing at the bottom of the bannerPane, you need to go to <br/>
src - scss - sections - _bannerpane.scss
<br/>
You can change tha value of `div[class*='col-'] {
    padding-top:0rem;
    padding-bottom:6rem;
  }`