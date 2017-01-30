First of all, you will need to install certain packages and clone Sefarad repository in your computer. Follow these steps to clone and install Sefarad:
* Download and extract the compressed files or clone the repository into your machine <br>
`git clone https://github.com/gsi-upm/sefarad-3.0.git`
* Configure and run Sefarad <br>
`python launch.py`<br>
* Open Sefarad. You can change the default localhost port (8080) by editing the web.py file.  
`http://localhost:8000`

After this, you will need to install some additional pluggins in order to import your custom dataset and create your own widgets inside Sefarad.

1. Install Luigi <br>
` pip install luigi`
2. Install Elastic Search (https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html)<br>
`pip install elasticsearch` <br>
And run it locally by default in port 9200 <br>
`./bin/elasticsearch`

From this point, you must have installed Sefarad successfully in your machine. Checkout <link> for more information about how to use and customize this framework.
