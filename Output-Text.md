# Outputting Text

We have provided 3 standard output formats: JSON, CSV and XML.

# Using JSON

First we need to create the factory:

     TextFactory factory = TextFactory.INSTANCE;

Next we need to set the adapter using the createText method and passing through which adapter you would want in this case JSON.

     text= factory.createText(TextTypes.JSON.name());

Below is how the CreateText method look like 

     public Text createText(String textType)
			throws Exception {
		Text text = texts.get(textType);
		if (text != null) {
				return text;
		} else {
			try {
				String name = Text.class.getPackage().getName();
				text = (Text) Class.forName(name+"."+textType).newInstance();
				texts.put(textType, text);
				return text;
			} catch (Exception e) {
					throw new Exception("\nThe text type is unknown!");
			}
		}

	} 

Finally create a JSON object and initiatialise it to the data you want to output in JSON format as below.

    JSONObject obj = new JSONObject();

The obj variable would be an array you wish to make into JSON.

# Using CSV

We need to do the exact same as above, except for this, we need to change the adaptor createText to and pass CSV to output the text in CSV format check the code below  

                 text= factory.createText(TextTypes.CSV.name());



create an array list to contain the data which you want to output as CSV. 

             List<String> list = new ArrayList<>();
Below is the method which will write a file containing csv data and the file format will be .csv 

             writeLine(writer, list);
#  Using XML

Also we need to do the exact same thing as above, except for this, we need to change the adaptor createText to and pass XML to output the text in XML format check the code below  

                 text= factory.createText(TextTypes.XML.name());


Create an arraylist and two Hashmaps  which will  refer the data to emptags  and the databaseMetadata. Below is the code 

     static ArrayList<String> emptags = new ArrayList<String>();

     static HashMap<String, String> databaseMetadata = new HashMap<String, String>();

     static HashMap<String, String> tagsTometadata = new HashMap<String, String>();

Below is the code that that actually converts the data to XML 

           try{
         DocumentBuilderFactory docFactory = DocumentBuilderFactory.newInstance();
         DocumentBuilder docBuilder = docFactory.newDocumentBuilder();
         Document doc = docBuilder.newDocument();
         Element rootElement = doc.createElement("Developers");
         doc.appendChild(rootElement);
         for(int i=0;i<emptags.size();i++){
            Element newElement = doc.createElement(emptags.get(i));
            if(tagsTometadata.containsKey(emptags.get(i))){
               if(databaseMetadata.containsKey(tagsTometadata.get(emptags.get(i)))){
                  newElement.appendChild(doc.createTextNode(databaseMetadata.get(tagsTometadata.get(emptags.get(i)))));
               }
            }
            rootElement.appendChild(newElement);
         }
         TransformerFactory transformerFactory = TransformerFactory.newInstance();
         Transformer transformer = transformerFactory.newTransformer();
         DOMSource source = new DOMSource(doc);
