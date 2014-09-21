### Em

When working with responsive webiste it is prefered to use Em as units

1em is equal to the current font size. 2em means 2 times the size of the current font. E.g., if an element is displayed with a font of 12 pt, then '2em' is 24 pt. The 'em' is a very useful unit in CSS, since it can adapt automatically to the font that the reader uses

### Respond JS
A fast & lightweight polyfill for min/max-width CSS3 Media Queries (for IE 6-8, and more)


### HTML 5 Semantic Markup
* header
* footer
* aside 
* article 
* small
* nav

### Overiding Core CSS
    
    <link href="css/boostrap.min.css" rel="stylesheet">
    <link href="css/custom.css" rel="stylesheet">



    -- Custom.css
    footer {
        padding: 2em 0;
        margin: 3em 0;
        border-top: 1px solid #ddd;
        color: #999;
    }
    
    .glyphicon {
        color: #cdae51;
    }
    .glyphicon-pushpin {
        color: #3F
    }

    /* Note: there is no space */
    .pull-right.img-responsive {
        margin: 0 0 1em 1em;
    }

    .btn-info { ... }  

### Offsets

    <article class="clas-lg-3 col-sm-4"></article>
    <article class="clas-lg-8 col-lg-offset-1 col-sm-7 col-sm-offset-1"></article>

### Jumbo Tron

    <div class="jumbotron">
        <img src="banner.jpg" class="pull-right">
        <h1>Title</h1>
        <p>Slogon Message</p>
    </div>

### Responsive Utilities

    .hidden-xs 
    .visible-*-*

### Responsive Images

    .img-responsive 
    .img-circle
    .img-rounded
    .img-thumbnail

### Glyph Icons

    <span clas="glyphicon glyphicon-pushpin">

### Table Data

    <div class="table-responsive">
        <table class="table table-striped table-condensed table-bordered">
        ...
        </table>
    </div>


### Breadcrumbs

    <ol class="breadcrumb">
        <li></li>   
        <li></li>   
        <li class="active"></li>   
    </ol>

### Responsive Navigation

    <nav class="navbar navbar-default navbar-inverse navbar-fixed-top" role="navigation">
       <div class="navbar-header">
          <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#collapse">
              <span class="sr-only">Toggle navigation</span>
              <span class="icon-bar"></span>
              <span class="icon-bar"></span>
              <span class="icon-bar"></span>
          </button>
       </div>
       <div class="collapse navbar-collapse" id="collapse">
           <ul class="nav navbar-nav">
               <li><a href="">Home</a></li>
               <li><a href="" class="active">Home</a></li> 
               <li class="dropdown"><a href="#" data-toggle="dropdown">About</a>
                   <ul class="dropdown-menu">
                       <li><a href="#">Submenu 1</a></li>
                       <li><a href="#">Submenu 2</a></li>
                   </ul>

               </li>
           </ul> 
       </div>
     











    
     