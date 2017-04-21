***
# Tools
## Slack
The team used [slack](https://slack.com/) as the primary source of communication. It was used to notify other team members of any changes to the repository and when to pull changes to ensure that each team member had the latest version of the files. Many team members also asked questions on Slack, which were promptly answered by other group members or were provided with resources to assist them with their question.  
## Github
[Github](https://github.com/) is the repository for the project. It allows collaboration between the team, who can work on separate parts of the project, and then merge all of the commits together in a single place.
Github also allow to define issues, so the whole team stays aware of critical points to work on, as well as version control, which allow to monitor websites iterations.  
## Github Pages
[Github Pages](https://pages.github.com/) allows a web page to be hosted from the repository. Combined with a CNAME, the website allows redirection from the URL directly into the Github Page Repository. In order for Github Pages to define the correct repository to display, the repository has to follow specific naming conventions.  
## Sublime Text
[Sublime Text](https://www.sublimetext.com/) is a text editor that has many features that assist with writing code. For HTML, Sublime will automatically fill tags and highlight keywords in easy-to-see colors for quick debugging.  
## Bootstrap 
[Bootstrap](http://getbootstrap.com/) version 3.3.7 is used to create the web pages faster by using the pre-existing classes to make many of the elements such as the navigation bar, the buttons and the columns. Bootstrap is extremely useful for grid-like layouts, but we tried to limit our use of that as much as possible to better practice with the basic html and css. The few pages that do use a multi-column grid are on the detailed Platforms page. Those pages contain 1 column holding an image, while the other column contains the details.  
## JSFiddle
[JSFiddle](https://jsfiddle.net/) is a free online application that allows a user to test CSS, HTML and JavaScript code within a web browser. Team members were able to edit the web pages without having to push changes to Github pages to see the results, which resulted in faster turnover.   
## Google Maps API
The [Google Maps API](https://developers.google.com/maps/) allows users to display maps on a web page. The team incorporated the API into the individual publisher pages for Nintendo, Microsoft Game Studios and Take 2 Interactive to show users the location of each company's headquarters.   
## Twitter Widget
The [Twitter Widget](https://dev.twitter.com/web/embedded-timelines) displays the Twitter feed of a handle, keyword or group of users. The Twitter Widget is used on each individual publisher’s page to show their company's’ Twitter feed. In the case of Take 2 Interactive, the feeds for its subsidiaries, Rockstar Games and 2K, are shown because Take 2 Interactive does not employ its own Twitter feed.   
## Namecheap
[Namecheap](https://www.namecheap.com/)provides URLs. Using a personalized URL makes it easier and more professional to advertise the webpage. A free domain name was provided by Namecheap for Education. The website is hosted on Github Pages. We use that URL to redirect the user to the Github Pages.  
## DataTables
[DataTables](https://datatables.net/) is a jQuery library that provides search, sort and pagination functionality to existing tables. The DataTable's plug-in is used on the tables for the main Game, Publisher and Platform pages to allow users to sort and search easily.   
## DigitalOcean
[DigitalOcean](https://www.digitalocean.com/) is used in our third phase to host our website. Ideally Digital Ocean can be used for web applications and can change and store data dynamically. Since it is cloud based, the team can scale our "droplets" (Digital Ocean's phrase for servers) based on our needs. Digital Ocean provides it's own console for users to manage their servers or users can SSH into the server. We found that it was best to SSH into the server directly instead of using Digital Ocean's console. The console had long lag times between input and execution of commands and we found it smoother to use SSH.   

Here are the specifications of the server we set up using Digital Ocean:
* Image: Ubuntu 16.04.1 LTS.    
* Size: $5/month
* No block storage
* Data Center: New York

After we created our server, we installed Apache and Web Server Gateway Interface and enabled mod_wsgi on our server. We then proceeded to clone our existing repository and moved it into our directory. To run our application, we set up a virtual environment by installing virtualenv and running venv. Additionally to connect Apache to our Flask app, we used a .wsgi file that contains information about our application and server. Flask will run off of our IP address and through port 80 in our app.py file. Finally, we run a command "python app.py &" to keep our program running in the background. 

## Python & Flask
[Flask](http://flask.pocoo.org/) is a web framework developed for [Python](https://www.python.org/).Flask is very versatile and allows users to test their applications locally before deploying to a web server such as Digital Ocean.  For the final phase of our project we used Flask to redirect users to the correct page they were seeking. The team wrote an app.py file that is located in our root folder. The app.py file contains a function for each page that a user can access. An example of a function is:

@app.route is a decorator and specifies that when a user tries to access ishinta.me/about, the function def about() will be called and app.py will render the about.html page. The correct templates are rendered using Jinja2 and AngulasJS in the individual html pages. 
## PlanningPoker    
[PlanningPoker](https://www.planningpoker.com/) is a free online planning poker site that provided the team a platform to conduct difficulty estimations for application functionalities. This should have been used before the team began working on the project; however, because this project is an extension of the previous 2 projects (IDB 1 & IDB 2), the planning poker estimation stage was conducted after the project had begun. Thus, our difficulty estimations for some of the user stories are not truthful to the Agile methodology. However, other user stories are.    

***