In this section we will explain how to create new widgets in Sefarad, or import existing ones. 
<!--
--Borrador
1.- create dashboard directory inside elements
2.- routing y elements html

  -index
  add new tab
<a data-route="gsicrawler" href="/gsicrawler">
            <iron-icon icon="visibility"></iron-icon>
            <span>GSI Crawler</span>
          </a>
  put section <my-element></my-element>


  -routing:
page('/gsicrawler',showFloatingButton,function(){
	app.route = 'gsicrawler';
    });

  -elements
Add paths to html inside elements
	<link rel="import" href="dashboard-gsicrawler/gsicrawler-greeting.html">

3. Add your Polymer plugins to bower_components if not included yet. Edit css if necessary
-->