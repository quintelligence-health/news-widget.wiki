The MIDAS news widget allows for an easy configuration to set up a new topic in the news sources that the user can select from the dropdown menu. 

![News Widget](https://github.com/joaopitacosta/images/blob/master/Newsw2.png)

The first thing that needs to be done is to add a new topic page in the "News Monitoring" section of the MIDAS News Dashboard (external dashboard), and configure the search with the available filters and options. 

![News Widget](https://github.com/joaopitacosta/images/blob/master/Newsw6.png)

Then, to add the new data source, the administrator of the MIDAS platform should:
1) open file scripts/quint/quint.js
2) on line 461 write: "addOption('er-x', 'Name of the news source')" where "x" should be replaced by an appropriate number
3) open file openva/src/main/java/fi/vtt/midas/controller/MidasController.java
4) on line 90 write: ER_TOPIC_KEYS.put("er-x", "$ER_TOPIC_KEY"); where $ER_TOPIC_KEY should be replaced with an appropriate API key from EventRegistry

For more information on this service please contact joao.pitacosta@quintelligence.com.

Back to the [main menu](https://github.com/quintelligence-health/news-widget/wiki)