This is a basic Nodejs server application, which loads the css files from the specified directory and parses them with the help of [CSS PARSER](https://github.com/reworkcss/css) module, which returns a parent JSON object containing the css classes as its child objects.

Now, the next thing which it does with the parsed css object is it creates two different JSON objects: 
**JSON object-1 :** This object is a hashMap from which we can find the css class names corresponding to a given property name, So here our key is the CSS_PROPERTY_NAME and value is an array of css class names

**JSON object-2 :** This object is a hashMap from which we can find the css properties corresponding to a given CSS class name, So here our key is the CSS_CLASS_NAME and value is an object containing css class definition

Both of the objects are loaded on the client side on his browser on first server hit and then the result of all of the user's queries are calculated on client side, and a list of css classes is shown to him in descending order of relevance score. Now the client can choose whatever the classes he wants to use in his html provided that the corresponding css file is included in his html page. 

There is major issue which is present in this app which is a client can not be able to know in which css file the the css-class is present. So, in our next release we will solve that problem
