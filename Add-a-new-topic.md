

To add a new use source, users should:
1) open file scripts/quint/quint.js
2) on line 461 write: "addOption('er-x', 'Name of the news source')" where "x" should be replaced by an appropriate number
3) open file openva/src/main/java/fi/vtt/midas/controller/MidasController.java
4) on line 90 write: ER_TOPIC_KEYS.put("er-x", "$ER_TOPIC_KEY"); where $ER_TOPIC_KEY should be replaced with an appropriate API key from EventRegistry