The tablefarm web  app is based on the express framework. 

MVC  
Functions, like processing images and getting data, have been abstracted to Functions/<thing>/<thing> 
All the HTML files are stored in views/ 
I haven't made any models - the functions talk to the database directly.


Static areas  
the public folder is static, so are the views/scripts and views/styles folders this means that the browser has easy access to them.

ejs  
It uses the ejs engine to make html files from templates. Notice that some templates have <% thingy %> this means that the page is given a variable called thingy and the page puts the value of the variable in that place before sending it to the user. ejs can also do for loops for building tables of tables of different lengths from one template! ember js is certainly worth a google.

Extensions
The front end can be further separated from the back end. Create an ejs server that serves the views and recieves json from the backend. Why? This means we could much easier create an android hybrid app.




