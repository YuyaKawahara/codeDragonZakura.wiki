フレームワークとは？




MVCとは？










レイルズは規約の強い言語です。ルールが多いと言っても過言ではありません。ただ、ルールがある程度あるからこそ、楽しく自由に開発が出来るのです。時折、魔法のような言語と形容されるこの言語は、規約に沿ってコードを書けば、素早く、楽しく自由自在にアプリケーションを作る事が出来るようになるのです。しかし、そんな魔法のような言語にも、欠点があって、裏で何が起きているかが分かりにくいので、歯車が合致しなかった時に暴走機関車のような状態になるやもしれないと。




そもそもレイルズという名前が付けられたのも、開発者DHHが俺が作ったレールの上を走ればスムーズに開発できるからという事でした。




動画 Mvcの流れ




Overview




-A controllers purpose is to receive requests from the browser(ties a method with a url). Routing decides which controller and its controller action receives which request. Each controller actions purpose is to collect information and provide it to the view, The views purpose is to display the collected information to the user in a readable format. The controller collects the information, not the view.




model controller etc naming rules, flow of creating an app




Rails is a framework written in Ruby that helps in building web applications. 




Ruby would be the raw materials of a house whereas, rails would be the frame of a house. 




Rails adheres to a strict RESTful routing pattern for the CRUD processes. 




Rails employs the philosophy of convention over configuration where most of the behind-the-scenes magic comes from the result of automation based on naming standards and common practices. 




When creating a rails app, a model should be made first. This is because everything else relies on these data as data is the base of an app. The controller exists to obtain data and the view exists to render data. Everything in an app is about serving and manipulating data so it makes sense to first build it.




In the sense of manipulating the keys of a piano, programming is about manipulating data.




https://www.quora.com/Is-computer-programming-really-just-about-manipulating-data-Why




rails technical sophistication examples are like making sure you are using the right gem versions, bundle install or bundle update, restarting local webszerver




A web application is a program that generates dynamic HTML for every single web request.  




Rails has a script called generator which makes the application development process much easier.







CRUD




RESTful routes for all of the controller actions. 




Create (new, create)

Read (index, show)

Update (edit, update)

Destroy(destroy)




The convention is that we use a method to render a page and then we use a method to make changes you inserted in that page rendered. 




The convention we have in Rails is that whenever we have a new page, we submit the form and it goes to a create page. The create page is where the form data gets checked against the validations and if it passes, saves into the database. If it doesn’t pass, we want to show the form again.




Gems




You could make features like paginations or login on your own but there are other Rails developers who have written code that does the job. In Rails, you could download snippets of code that you can use in your project and these snippets are called gems.




MVC




Browser sends a request and the web server receives that request and passes it onto the router. The router dispatched the request to a specific action on a controller. A controller is a Ruby class and an action is a Ruby method that we write to handle a request. A controller interacts with another Ruby class called a model to access data from a database model OR run business logic. The controller then passes the data to the view template. Then the view template uses HTML to display the data which is then sent back to the browser as a reponse.




Rails follows an MVC pattern where it uses models(classes), views(pages) and controllers(routing hub between external requests, internal processes and the ultimate output) to manage the request-response cycle.




When the browser makes a request to the web server, a route parses the request and passes it to the controller. The controller then calls the model to do some work. The controller takes the result of that work and finds the view, returns it back to the browser.




GET and POST request are both HTTP requests and they carry a header and a body. The header has info like the HTTP method and request URL. The GET request URL asks for what URL to receive an information FROM whereas, the POST url asks for what URL to send and information TO.




Migrations




-changing the structure of a database, new version of a database. You can use migrations to manage an entire database structure. Migrations are Ruby files that you create — to build and modify your applications database overtime. The migration file contains schemas. With migrations, you don’t have to manually manage updates to your database. When you want to make an update to the database, you make a migration file and execute the migration. The migration file is timestamped so it knows in which order the update to the database was made. 




Database migrations are used any time you need to change. Database migrations are actually Ruby classes and the change method is called when the migration is run. 




When you make a model, it doesn’t automatically go into your database. The database is the place you store data but it does not live within ruby or rails but in a storage unit. Default storage of Rails is SQLite3. Rails handles most of the data handling but now when it comes to adding a new model or updating a model. We update it using migration.




Your database is not included in other peoples application but you can pass on a migration file to other developers, making it easy to recreate your exact database by running the migration. 




You can also rollback migrations so you can go back to the previous state of your database.




-Information is stored in a DB. Think of a database as a bunch of interconnected spreadsheets, called database tables. 

-The generate migration command can be used to change the structure of a database or creating a new one. 

-migration is agnostic, it works on whatever the database is. You write a migration once and it runs on any database.




Models-models deal with the database as it handles passing information to and from the database. The model represents data and does nothing else. The model is a noun and the description of the thing. The model represents your applications data and rules for manipulating that data. Application is referred to as the state and the rules for manipulating this data is known as business logic. All changes to the application state must pass through the model layer. Models manage the interactions between your application and a corresponding database table. The bulk of your applications business logic(code that manipulates data) should be in the models. Each table in your database is represented by a class(model) in your application. Each row of that table is represented by an instance(object) of that class, each column is the attribute(property of an object) of an object. 




-Model represents data and does nothing else. Model is the data, controller manipulates the model and the view simply displays data. 




-Including attributes in the model command allows us to not have to edit the migration file. 




-When a model object is queried from the database, an ActiveRecord_relation object is returned and that objet has an each method equipped to it. So you can use the each method in the view to loop through the items in this object.




-schema shows the current database state which gets updated whenever a database migration is ran. 

-associations are relationships between multiple models in your application. 

-validations are rules to ensure that only valid data is stored in the database. Add validation rules to make sure that only good data makes it into your database.

-A model name should be a singular form and uppercase corresponding to its table name.

-models are built on top of a gem called ActiveRecord(AR is the M in MVC, the model itself) so you will see how your model inherits from the ActiveRecord::Base. The AR is an implementation of the object-relational mapping pattern. The ORM is the magic layer between an application and a database that transforms data in the from of objects into relational data that can be stored in the database.

-A rails model is a Ruby class that can manipulate database records. There are other ways to perform CRUD operations on database like SQL but the active record(model) does the job in Rails. 

-Since the model performs CRUD operations in the database, it should be given a description of every database column as below*




rails g model ModelName ColumnName:ColumnOneType ColumnTwoName:ColumnTwoType




-a model generates a migration file which describes the changes that we will be making to the database. Then we run




rails db:migrate 




to create the table and update the schema.




Your app should have one model for every different object type aka table. 




A model class exits to instantiate objects which has the same attributes. 




migrations allow you to easily manage your database. Since the database is different among developers, you can easily run the migration command to replicate the database of an application.




https://selftaughtcoders.com/from-idea-to-launch/lesson-15/managing-database-with-laravel-5-migrations/




-The model does the basic database CRUD and validation, search and relating multiple models. The model is the gateway of you data and listens to the orders by the controller. 




Database design




A database is simply an organized way to store data. If we were thinking about a web app, a user may enter a web form and that data would become a record being added into the database.




It is important to work on database normalization which is a process that eliminates redundancy and organizes data efficiently. The key to avoiding duplicate information across tables is to make sure each table only describes one thing. If the books table includes detailed information about an author, we are storing that authors information redundantly, wherever her book appears.




All database handling is done in the model in Rails.




The rails way is to build your applications functionality and then add migrations to build up your database. 




ORM




Object relational mapping is an attempt to map the notion between an object and a relational database so they can talk to each other in an easier way.




Each table is a spreadsheet and the columns represents the table attributes. Each instance of data is represented by the rows.




Data in different sheets are connected with each other by referring to a column number aka foreign id.




To interact with the database, sql is used.




http://tech.lalitbhatt.net/2014/07/object-relationship-mapping-orm.html




Associations




#comments becomes a nested resource within articles. Nested resources captures hierarchical relationships,

#resources that are children of other resources

#Nested routes also allow you to reflect this relationship into your routing.




@article.comments allows one to retrieve all the comments belonging to that article as an array. 




Database seeding-rails db:seed inserts data in the table without having to go into the terminal console each time we go to a different environment.




Associations-AR associations describe the relationships between models. 




Views-generates HTML to be sent back to the browser. A views purpose is to display information which a controller action collected to the user in a human readable format. 




-ERB templates are used to insert ruby code into HTML files

-Helpers are methods that can be used within your views. 

-<% …%> is used to execute ruby and <%= … %> tags output Ruby code.




partials




partials are used so that you wont duplicate your code in the view related files.




Router-determines which controller action to send the request to. Often, there is more than one route to each controller, and different routes can be served by different actions. Each actions purpose is to collect information to provide it to a view. 




The router is the doorman of your application. When an HTTP request arrives from a user’s browser, it needs to know which controller action(method inside the controller) should run. 




The router is basically just a matching service which looks at the HTTP verb and the URL that is being requested and matches it with the appropriate controller action that needs to be run.




Another thing that goes on when a request enters an application is that Rails grabs all the parameters that came in with the request and makes them available in a special hash called params which can be used for forms.




Interaction with the user always starts with how they send some specific information to the route whether it is a get or a put request.




Resources-builds a set of routes for your application.




Nested resource-When one resource belongs to another resource, you can add it as a nested resource. Lessons belonging to Courses.




resources :courses do

    resources :lessons

end




This tells Rails that lessons are only available inside courses.




Root




The most important route in a file is the root url where the users should be deposited when they land on the index url which is /.




root 'welcome#index' tells rails to map a request to the root of the application to the welcome controllers index action.




root 'kittens#index' #kittens controller, index action. What ultimately gets rendered at the end of this index action becomes the root file.




The root route should be at the top of the file since it is the most popular and should be matched first. 




courses_path is a ruby helper method which is equivalent to the route such as /courses etc. You don't have to write things out explicitly.




So when you are redirecting to an index path, you can write down courses_path which will send a HTTP request to it with the updated index page. 




RESTful routes




REST-there are really only 7 different types of things that you usually want to do with an individual resource aka thing in your database or data model.




The URL(uniform resource locator) tells where the resource is located. You can invoke HTTP verbs on this URL to invoke the resource. Data responded back is the resource and form of the data is its representation whether it being JSON or XML.




A resource is everything which is accessible using a URL. A resource is an object with a type an associated data. It has methods like GET and PUTS which can operate on it.




Any information that can be named is a resource.




The REST architecture advocates that HTTP should be used in a way which it was envisioned. Lookups should use GET requests, PUT, POST and DELETE requests should be used for mutation, creation and deletion of data. 




There are basically seven types of CRUD actions you can do to a resource, or an object like a blog post or user , something that has its own database model. 




The model class is the object that performs the CRUD operations on the database. 




resources gives us access to all controller actions by pointing towards a controller resources :post




Actions on database records are guided not by REST principles but by CRUD.




https://www.safaribooksonline.com/library/view/restful-rails-development/9781491910849/ch04.html




REST and CRUD are two different paradigms. 




REST is an architectural style for applications. REST resources can be a result of different db queries and the REST server nor the client needs to know how the queries are constructed or where the data comes from.




A URL is the endpoint where the resource is located. Whatever thing you access with a URL is a resource, whether it be web page, image, video. It can also be a result of getting users from a database. JSON is the representation of the resource. Instead of thinking in physical file, think in resources. 




https://stackoverflow.com/questions/10799198/what-are-rest-resources




statelessness




everything the back end needs to know to perform a task is sent in a single request.




https://www.quora.com/What-is-REST-architecture




-Everything is a resource




The internet is all about getting data like a web page, video, image or like a dynamic output like getting customers from a database who fall into some category. 




visualize everything as a resource




-Every resource is identified by a unique identifier




The web identifies all resources using a URI.




-resource is a term used to describe a collection of similar objects. You can perform a CRUD operation on these items of a resource.




Rails provides a resources method to declare a REST resource.




https://www.codeproject.com/Articles/283550/Implementing-important-principles-of-REST-using




Controller-A controllers purpose is to receive specific requests for the application. Routing decides which controller receives which requests. An important distinction to make is that the controller is where the information is collected and the view simply displays that information. A controller is simply a Ruby class with methods like show and new that correspond with the various actions in your application. 




-an actions main purpose is to collect information to provide it to the view.




-controllers in an app inherits from an ApplicationController which in turn inherits from ActionController:Base.

-Instance variables are used to pass data from the controller to the view.

-controllers are lower case and plural




-The controller you make using g controller inherits from the Application controller which inherits from the active controller:base. It is inside this generated controller where you define methods that become the action of this controller.




The controllers purpose is to send requests to the appropriate controller.




https://teamtreehouse.com/community/can-someone-explain-what-exactly-business-logic-means-in-a-simple-manner-mvc




private method




public, private and protected refers to the accessibility of the methods. Default is public. Private methods can only be called within the class that it is being defined. 




This method is used for occasions when you want to reuse code which would be used within a controller action.




actioncontroller:base




action controllers are at the core of a web request. The actions in a generated controller executes on a request and either renders a template or redirects to another action.




actions by default render a template that corresponds with the directory structure of the controller and action inside the view directory. The index action in a Postscontroller would be in app/views/posts/index.html.erb.




The create action will not render a template. After creating a post, it initiates a redirect instead. Then a re-request of an url will be sent redirect_to posts_path and the the action corresponding to that url will be triggered. 




https://stackoverflow.com/questions/8571803/what-does-rails-do-after-redirect-to-or-render-in-controller?rq=1




The render and redirect method makes up the archetype of a Rails application. get and show, do and redirect. Most actions are variations of this.




The render method returns the object back to the new template. Rendering will be done with the same request of the form submission but redirect_to will tell the browser to issue another request.




parameters-a request parameter, whether it comes from a query string in a url of through a form is available through the params method which returns a hash




/posts?category=All&limit=5 




will include { "category" => "All", "limit" => "5" } in params.




http://api.rubyonrails.org/classes/ActionController/Base.html




Params-represents part of a url used to request a page or values from a form.




As a beginner, it is important to understand what a param is and where its syntax comes from as well as what a strong parameter is. 




Params is a method that is accessible in a controller through a special hash named params. The syntax goes params[ ] and is the same as say fruits = {apple: “red", grape: “purple”} and it uses fruits[:grape] to get the value out of the grape key. When we do params[:id] in a Rails application controller, we are getting the value in the id. It is a method and it returns a hash of the requested parameters. Technically it is a method which returns a hash but we tend to call it a params hash. 




A parameter is a value that is passed into a function.




There are two possible params in a web application, one from a query string and another through HTML web forms.




-@article = Article.find(params[:id])




We are using the Article.find method to find an article and the params[:id] is used to pull out the ID from a request.




Strong parameters are used to restrict which parameters to accept for attribute updates. This prevents from users to access sensitive model attributes. It is not smart to accept whatever is sent via the params hash but we should use a Strong Parameter and use the two methods require and permit. These methods help you declare which attributes you would like to accept. 




REST(representational state transfer)-a client server software architecture. REST deals with the representation of resources, and resources correspond to models. In RESTful architectures, clients initiate requests to server. Servers process those requests and return responses to the clients. Within the scope a rails application, the server that processes requests and returns responses is the controller. The controller interacts with the client through a collection of common URLs and HTTP verbs. 




resources = model in the Rails context




The default RESTful actions are index, show, new, edit, create, update, destroy




GET request for a resource returns the data from the corresponding model

PATCH request updates the model with new information

DELETE request destroys the model

index displays a list of all resources,

new displays a form for creating a new resource,

edit action displays a form for editing and existing resource




Params-parameters are values, information passed into a function.




Two types of params are mostly used in web apps. First is params as part of a url. The second is through post data from forms.




Forms




You use a form builder object to create a form in rails. The form builder object is associated with a object model and is used to generate fields associated to the model.




<%= form_for :article do |f| %>

  <p>

    <%= f.label :title %><br>

    <%= f.text_field :title %>

  </p>

 

  <p>

    <%= f.label :text %><br>

    <%= f.text_area :text %>

  </p>

 

  <p>

    <%= f.submit %>

  </p>

<% end %>




The form builder object is yielded as the variable f in the above. Then we can use methods like label and text_field which the form builder object has.




When a form is submitted, the fields of a form is sent to Rails as parameters. These parameters can be referenced inside controller actions.




http://www.alexreisner.com/code/form-builders-in-rails




Programming flow




Whenever you add a new feature, use the below process:



1.Generate models needed
2.Update database
3.Generate controllers needed
4.Add in URLs
5.Fill in models
6.Fill in controllers and views




Other




#post_params is an argument and a private method to the create method

def create

@post = Post.create(post_params)

end




private




def post_params  

  params.require(:post).permit(:image, :caption)

end




params is an instance of ActionController::Parameters, which provides methods such as require and permit. 




The require method ensures that a specific parameter is present, if not throws an error.




The permit method returns a copy of the parameters object, returning only the permitted keys and values. When creating a new active record model, only the permitted attributes are passed into the model. 




https://stackoverflow.com/questions/18424671/what-is-params-requireperson-permitname-age-doing-in-rails-4




redirect_to method




This method redirects the browser to the targeted parameter. 




Code flow




https://scotch.io/tutorials/build-a-blog-with-ruby-on-rails-part-1




create model




rails g model Post title:string body:text




#for every post created, we want to be able to add a title and a body of text. This should be saved to the database when the submit button is clicked. Thus, we will have a post table with a title and body column. 




migrate




rails db:migrate




#I assume that the db structure gets changed by this command




Instilling simple_form and bootstrap says




#Gemfile




gem 'simple_form', '~> 3.2'

gem 'bootstrap-sass', '~> 3.3’




run bundle install 




create posts controller rails g controller Posts




glossary




before_action-dry avoiding repeating same code




 before_action :find_post, only: [:edit, :update, :show, :delete]




def find_post

    @post = Post.find(params[:id])

end




render vs redirect




render is a normal page load. render is used to re-dsiplay the form with the same entry, when a model fails to save. 




redirect re-requests a URL. redirect should be used for POST requests such as create, update when you don’t want users to resubmit the request when its done which may lead to duplication. When a user refreshes or clicks the back button, a put request won’t be sent but it will be a get request. 




redirect_to will redirect the browser to a specified parameter. route helper takes the first column which gives you the name of the route. You can append the route name with a _path.




users GET    /users(.:format)          users#index

          POST   /users(.:format)          users#create

new_user GET    /users/new(.:format)      users#new

edit_user GET    /users/:id/edit(.:format) users#edit

     user GET    /users/:id(.:format)      users#show

          PUT    /users/:id(.:format)      users#update

          DELETE /users/:id(.:format)      users#destroy




route helpers are more dynamic than hard coding and is likely to sustain changes. Enhances readability. 




https://learn.co/lessons/rails-url-helpers-readme




https://stackoverflow.com/questions/8700759/using-rails-helpers-to-render-partials




render parameter





オプション 

説明 


:action 

他のアクションのテンプレートを表示 


:partial 

部分テンプレートを呼び出して表示 


:template 

テンプレートを指定して表示 


:layout 

レイアウトを指定 


:file 

ファイルを指定して表示 


:text 

任意のテキストを指定して表示 


:xml 

指定されたテキストを表示し、コンテンツタイプをapplication/xmlに設定 


:json 

指定されたテキストを表示し、コンテンツタイプをtext/x-jsonに設定 


:update 

ブロックで処理を行い表示 


:inline 

ビューとするソースコードを直接指定 


:nothing 

何も表示しない 


:status 

ステータスコードを制御 





params[:parametername]




gets the value that has been sent from a URL or value entered through a form. provides two methods:require and permit. 




partial-allows us to reuse layouts across multiple pages. Starts with an underscore symbol.




raw-outputs without escaping a string.




do and ends are code blocks




save method returns true when it is able to save to the database and returns false when unable like for a validation error. save method can be used for flow control. new creates an object but does not save it. create creates an object and saves it(new + save) but it will create an object even if it fails to save. 




the new method creates a new instance of a model




@post = Post.new




Post.new means “Hey Post model, we are going to make another one of you”




@post means to send the new model we created to the view.




@post now has the address to the instance model Post




the new method only saves to the memory but not to the database. Using the save method automatically runs sql code which saves the newly instantiated model to the db.




instance methods are called on upon instantiation of a object.




resources :posts #posts is an option that starts the controller name




setters are used to set an instance variable and a getter is used to receive the value of an instance variable. 




:presence :true validates whether attributes for validations present




SPA SSR React AWS Rails API SQL tuning OAuth2.0 i18n yamlキーが同じ　yamlで




When you enter localhost3000/books/new without a controller action defined, the error goes new action is not found. This shows how the path automatically goes to the controller action when it is requested by the user. 




The controller looks for a view by convention. The lists controller will look in the lists folder and the index action will look at the index.html.erb file.




render :new where :new stands for new.html.erb




routes prefix names are known as paths. A get request is made to the /lists/new URL which in turn maps to the lists#new controller action. The page rendered to the user through the new action will have a form included for a user to fill out. When the user submits the form, a POST request will be sent, mapped to the lists path and eventually goes to he lists#create action. The controller will process that request and the information will be saved. 




localhost3000 is a loopback address which points to your machine.




Article.all refers to the article model and uses the all class method which returns an array of all articles in the database.




Enumerables




The enumerable module allows one to traverse, sort, search and manipulate through collections.




The each method is Rubys preferred way to iterate across a collection.




The each method belongs to the Array, Hash and other collection classes. The "do" keyword signifies a beginning of a block of code.




The variable name within the pipe is value which gets passed into the code block. In the case of each, the argument that is getting iterated is referred. 




<% @articles.each do |article| %>




@articles points to the collection gathered from @articles = Article.all in the controller file. 




rails c

@articles = Article.all




#<ActiveRecord::Relation [#<Article id: 1, title: "baa", text: "bee", created_at: "2017-08-31 08:34:42", updated_at: "2017-08-31 08:34:42">, #<Article id: 2, title: "baa", text: "bee", created_at: "2017-08-31 08:36:12", updated_at: "2017-08-31 08:36:12">, #<Article id: 3, title: "baat", text: "beet", created_at: "2017-09-01 05:07:02", updated_at: "2017-09-01 05:07:02">]>




上記のarticleに一個一個に対してeachで引っ張ってきて、article変数が指す値として、doから始まるコードブロックの中に渡されると。




Modules




modules are about providing methods you can use across multiple classes. Modules are useful as you can use them across multiple classes but wont have to repeat them by writing them in a class.




モジュールにはメソッドが定義されていると。そのメソッドをクラスが使いたい時に使うことが出来ると。複数のクラスが複数回メソッドを使うこともあるので、そのクラスの中には定義されずに、モジュールとして定義されている。モジュール、組み替えられる部品という意味からなるように、いつでもモジュールという部品を取ってきてクラスに組み込むことが出来る。




http://ruby-for-beginners.rubymonstas.org/advanced/modules.html




You can access a method in a module through the dot operator.




https://learnrubythehardway.org/book/ex40.html





Conflicting modification on 2017年7月3日 20:25:42:


Rails is a framework written in Ruby that helps in building web applications. 




Ruby would be the raw materials of a house whereas, rails would be the frame of a house. 




Rails adheres to a strict RESTful routing pattern for the CRUD processes. 




Rails employs the philosophy of convention over configuration where most of the behind-the-scenes magic comes from the result of automation based on naming standards and common practices. 




When creating a rails app, a model should be made first. This is because everything else relies on these data as data is the base of an app. The controller exists to obtain data and the view exists to render data. Everything in an app is about serving and manipulating data so it makes sense to first build it.




rails technical sophistication examples are like making sure you are using the right gem versions, bundle install or bundle update, restarting local webserver




A web application is a program that generates dynamic HTML for every single web request.  




Rails has a script called generator which makes the application development process much easier.




CRUD




RESTful routes for all of the controller actions. 




Create (new, create)

Read (index, show)

Update (edit, update)

Destroy(destroy)




The convention we have in Rails is that whenever we have a new page, we submit the form and it goes to a create page. The create page is where the form data gets checked against the validations and if it passes, saves into the database. If it doesn’t pass, we want to show the form again.




Gems




You could make features like paginations or login on your own but there are other Rails developers who have written code that does the job. In Rails, you could download snippets of code that you can use in your project and these snippets are called gems.




MVC




Browser sends a request and the web server receives that request and passes it onto the router. The router dispatched the request to a specific action on a controller. A controller is a Ruby class and an action is a Ruby method that we write to handle a request. A controller interacts with another Ruby class called model to access data from a database model OR run business logic. The controller then passes the data to the view template. Then the view template uses HTML to display the data which is then sent back to the browser as a reponse.




Rails follows an MVC pattern where it uses models(classes), views(pages) and controllers(routing hub between external requests, internal processes and the ultimate output) to manage the request-response cycle.




When the browser makes a request to the web server, a route parses the request and passes it to the controller. The controller then calls the model to do some work. The controller takes the result of that work and finds the view, returns it back to the browser.




Migrations




-changing the structure of a database, new version of a database. You can use migrations to manage an entire database structure. Migrations are Ruby files that you create — to build and modify your applications database overtime. The migration file contains schemas. With migrations, you don’t have to manually manage updates to your database. When you want to make an update to the database, you make a migration file and execute the migration. The migration file is timestamped so it knows in which order the update to the database was made. 




Database migrations are used any time you need to change. Database migrations are actually Ruby classes and the change method is called when the migration is run. 




When you make a model, it doesn’t automatically go into your database. The database is the place you store data but it does not live within ruby or rails but in a storage unit. Default storage of Rails is SQLite3. Rails handles most of the data handling but now when it comes to adding a new model or updating a model. We update it using migration.




Your database is not included in other peoples application but you can pass on a migration file to other developers, making it easy to recreate your exact database by running the migration. 




You can also rollback migrations so you can go back to the previous state of your database.




-Information is stored in a DB. Think of a database as a bunch of interconnected spreadsheets, called database tables. 

-The generate migration command can be used to change the structure of a database or creating a new one. 

-migration is agnostic, it works on whatever the database is. You write a migration once and it runs on any database.




Models-models deal with the database as it handles passing information to and from the database. The model represents data and does nothing else. The model is a noun and the description of the thing. The model represents your applications data and rules for manipulating that data. Application is referred to as the state and the rules for manipulating this data is known as business logic. All changes to the application state must pass through the model layer. Models manage the interactions between your application and a corresponding database table. The bulk of your applications business logic(code that manipulates data) should be in the models. Each table in your database is represented by a class(model) in your application. Each row of that table is represented by an instance(object) of that class, each column is the attribute(property of an object) of an object. 




-schema shows the current database state which gets updated whenever a database migration is ran. 

-associations are relationships between multiple models in your application. 

-validations are rules to ensure that only valid data is stored in the database. Add validation rules to make sure that only good data makes it into your database.

-A model name should be a singular form and uppercase corresponding to its table name.

-models are built on top of a gem called ActiveRecord(AR is the M in MVC, the model itself) so you will see how your model inherits from the ActiveRecord::Base. The AR is an implementation of the object-relational mapping pattern. The ORM is the magic layer between an application and a database that transforms data in the from of objects into relational data that can be stored in the database.

-A rails model is a Ruby class that can manipulate database records. There are other ways to perform CRUD operations on database like SQL but the active record(model) does the job in Rails. 

-Since the model performs CRUD operations in the database, it should be given a description of every database column as below*

-active record is smart enough to map model attributes and table columns.

-every rails model can be initialized along with its attributes which automatically gets mapped to its respective table columns, The reason why the model name is capital is because we are referring to the model class. 
1.new instance from the model class
2.attributes that came along with the model gets mapped to the columns
3.model gets saved to the objects being wrapped around the database and the columns gets saved as well. Object is wrapped around a row and updating that objects reflects on the column.




rails g model ModelName ColumnName:ColumnOneType ColumnTwoName:ColumnTwoType




-a model generates a migration file which describes the changes that we will be making to the database. Then we run




rails db:migrate 




to create the table and update the schema.




Your app should have one model for every different object type aka table. 




Associations




#comments becomes a nested resource within articles. Nested resources captures hierarchical relationships,

#resources that are children of other resources

#Nested routes also allow you to reflect this relationship into your routing.




@article.comments allows one to retrieve all the comments belonging to that article as an array. 




Devise-Devise is a gem built on top of warden where warden is in charge of cookie handling and where Devise is in charge of methods, controllers, classes, view etc.




Database seeding-rails db:seed inserts data in the table without having to go into the terminal console each time we go to a different environment.




Associations-AR associations describe the relationships between models. 




Views-generates HTML to be sent back to the browser. A views purpose is to display information which a controller action collected to the user in a human readable format. 




-ERB templates are used to insert ruby code into HTML files

-Helpers are methods that can be used within your views. 

-<% …%> is used to execute ruby and <%= … %> tags output Ruby code.




Router-determines which controller action to send the request to. Often, there is more than one route to each controller, and different routes can be served by different actions. Each actions purpose is to collect information to provide it to a view. 




The router is the doorman of your application. When an HTTP request arrives from a user’s browser, it needs to know which controller action(method inside the controller) should run. 




The router is basically just a matching service which looks at the HTTP verb and the URL that is being requested and matches it with the appropriate controller action that needs to be run.




Another thing that goes on when a request enters an application is that Rails grabs all the parameters that came in with the request and makes them available in a special hash called params which can be used for forms.




Interaction with the user always starts with how they send some specific information to the route whether it is a get or a put request.




Resources-builds a set of routes for your application.




Nested resource-When one resource belongs to another resource, you can add it as a nested resource. Lessons belonging to Courses.




resources :courses do

    resources :lessons

end




This tells Rails that lessons are only available inside courses.




Root




The most important route in a file is the root url where the users should be deposited when they land on the index url which is /.




root 'kittens#index' #kittens controller, index action. What ultimately gets rendered at the end of this index action becomes the root file.




The root route should be at the top of the file since it is the most popular and should be matched first. 




courses_path is a ruby helper method which is equivalent to the route such as /courses etc. You don't have to write things out explicitly.




So when you are redirecting to an index path, you can write down courses_path which will send a HTTP request to it with the updated index page. 




RESTful routes




There are basically seven types of CRUD actions you can do to a resource, or an object like a blog post or user , something that has its own database model. 




The model class is the object that performs the CRUD operations on the database. 




resources gives us access to all controller actions by pointing towards a controller resources :post




Controller-A controllers purpose is to receive specific requests for the application. Routing decides which controller receives which requests. An important distinction to make is that the controller is where the information is collected and the view simply displays that information. A controller is simply a Ruby class with methods like show and new that correspond with the various actions in your application. 




-controllers in an app inherits from an ApplicationController which in turn inherits from ActionController:Base.

-Instance variables are used to pass data from the controller to the view.

-controllers are lower case and plural




Params-represents part of a url used to request a page or values from a form.




Params are accessible in a controller through a special hash named params.




A parameter is a value that is passed into a function.




Strong parameters are used to restrict which parameters to accept for attribute updates. This prevents from users to access sensitive model attributes. It is a security feature to prevent people to randomly pass in information in the parameters. We don't want people to put in malicious code into our forms and that being saved into our database.




REST(representational state transfer)-a client server software architecture. REST deals with the representation of resources, and resources correspond to models. In RESTful architectures, clients initiate requests to server. Servers process those requests and return responses to the clients. Within the scope a rails application, the server that processes requests and returns responses is the controller. The controller interacts with the client through a collection of common URLs and HTTP verbs. 




resources = model in the Rails context




The default RESTful actions are index, show, new, edit, create, update, destroy




GET request for a resource returns the data from the corresponding model

PATCH request updates the model with new information

DELETE request destroys the model

index displays a list of all resources,

new displays a form for creating a new resource,

edit action displays a form for editing and existing resource




Params-parameters are values passed into a function.




Two types of params are mostly used in web apps. First is params as part of a url. The second is through post data from forms.




Programming flow




Whenever you add a new feature, use the below process:



1.Generate models needed
2.Update database
3.Generate controllers needed
4.Add in URLs
5.Fill in models
6.Fill in controllers and views




Other




#post_params is an argument and a private method to the create method

def create

@post = Post.create(post_params)

end




private




def post_params  

  params.require(:post).permit(:image, :caption)

end




params is an instance of ActionController::Parameters, which provides methods such as require and permit. 




The require method ensures that a specific parameter is present, if not throws an error.




The permit method returns a copy of the parameters object, returning only the permitted keys and values. When creating a new active record model, only the permitted attributes are passed into the model. 




https://stackoverflow.com/questions/18424671/what-is-params-requireperson-permitname-age-doing-in-rails-4




redirect_to method




This method redirects the browser to the targeted parameter. 




Code flow




https://scotch.io/tutorials/build-a-blog-with-ruby-on-rails-part-1




create model




rails g model Post title:string body:text




#for every post created, we want to be able to add a title and a body of text. This should be saved to the database when the submit button is clicked. Thus, we will have a post table with a title and body column. 




migrate




rails db:migrate




#I assume that the db structure gets changed by this command




Instilling simple_form and bootstrap says




#Gemfile




gem 'simple_form', '~> 3.2'

gem 'bootstrap-sass', '~> 3.3’




run bundle install 




create posts controller rails g controller Posts




glossary




before_action-dry avoiding repeating same code




 before_action :find_post, only: [:edit, :update, :show, :delete]




def find_post

    @post = Post.find(params[:id])

end




render vs redirect




render is a normal page load. render is used to re-dsiplay the form with the same entry, when a model fails to save. 




redirect re-requests a URL. redirect should be used for POST requests such as create, update when you don’t want users to resubmit the request when its done which may lead to duplication. When a user refreshes or clicks the back button, a put request won’t be sent but it will be a get request. 




redirect_to will redirect the browser to a specified parameter. route helper takes the first column which gives you the name of the route. You can append the route name with a _path.




users GET    /users(.:format)          users#index

          POST   /users(.:format)          users#create

new_user GET    /users/new(.:format)      users#new

edit_user GET    /users/:id/edit(.:format) users#edit

     user GET    /users/:id(.:format)      users#show

          PUT    /users/:id(.:format)      users#update

          DELETE /users/:id(.:format)      users#destroy




route helpers are more dynamic than hard coding and is likely to sustain changes. Enhances readability. 




https://learn.co/lessons/rails-url-helpers-readme




https://stackoverflow.com/questions/8700759/using-rails-helpers-to-render-partials




render parameter





オプション 

説明 


:action 

他のアクションのテンプレートを表示 


:partial 

部分テンプレートを呼び出して表示 


:template 

テンプレートを指定して表示 


:layout 

レイアウトを指定 


:file 

ファイルを指定して表示 


:text 

任意のテキストを指定して表示 


:xml 

指定されたテキストを表示し、コンテンツタイプをapplication/xmlに設定 


:json 

指定されたテキストを表示し、コンテンツタイプをtext/x-jsonに設定 


:update 

ブロックで処理を行い表示 


:inline 

ビューとするソースコードを直接指定 


:nothing 

何も表示しない 


:status 

ステータスコードを制御 





params[:parametername]




gets the value that has been sent from a URL or value entered through a form. provides two methods:require and permit. 




partial-allows us to reuse layouts across multiple pages. Starts with an underscore symbol.




raw-outputs without escaping a string.




do and ends are code blocks




save method returns true when it is able to save to the database and returns false when unable like for a validation error. save method can be used for flow control. new creates an object but does not save it. create creates an object and saves it(new + save) but it will create an object even if it fails to save. 




the new method creates a new instance of a model




@post = Post.new




Post.new means “Hey Post model, we are going to make another one of you”




@post means to send the new model we created to the view.




@post now has the address to the instance model Post




the new method only saves to the memory but not to the database. Using the save method automatically runs sql code which saves the newly instantiated model to the db.




instance methods are called on upon instantiation of a object.




resources :posts #posts is an option that starts the controller name




setters are used to set an instance variable and a getter is used to receive the value of an instance variable. 




:presence :true validates whether attributes for validations present




SPA SSR React AWS Rails API SQL tuning OAuth2.0 i18n yamlキーが同じ　yamlで




When you enter localhost3000/books/new without a controller action defined, the error goes new action is not found. This shows how the path automatically goes to the controller action when it is requested by the user. 




The controller looks for a view by convention. The lists controller will look in the lists folder and the index action will look at the index.html.erb file.




render :new where :new stands for new.html.erb




routes prefix names are known as paths. A get request is made to the /lists/new URL which in turn maps to the lists#new controller action. The page rendered to the user through the new action will have a form included for a user to fill out. When the user submits the form, a POST request will be sent, mapped to the lists path and eventually goes to he lists#create action. The controller will process that request and the information will be saved. 




localhost3000 is a loopback address which points to your machine.




Article.all refers to the article model and uses the all class method which returns an array of all



1.We’ll name the second private method “find_post”. It is used to extract from the hash of parameters sent by URL from the client browser the “:id” value, and then look into the “posts” database (corresponding to the “Post” Model) for the post with that “id”. This post object is then returned in the “@post”, which is called an instance variable (because of the “@”) and is now available in our “views”, as opposed to a local variable.
2.


Our “show” action is meant to show the selected post. From the params in the URL, the controller will direct to the right post in the database. 




if @post.save

          redirect_to @post, notice: “The post was created!”

     else




#we redirect to the post that was made




The Rails convention states that by default, the Posts controller will automatically look for and render views with file names corresponding to our Posts actions names, without any need for explicit mention at the end of the controller action. For instance, the Posts#index action will automatically look for a index.html.erb template in the controller’s view path app/views/posts/ and render it. 




Again, Rails has conventions. Whenever we have a new page, we submit the form and it goes to a create page. 




Why we instantiate an object in the new action-the new action needs to instantiate an object because the action renders a form. Right, its an action that renders the form where you can create a new whatever. But we are using a form_for which needs the instantiated object to render that form. Without the instantiation, the form cannot be created. 




Instance variables 




We use the @symbol for a variable to be an instance variable which gives the view access to this variable. Without he @ symbol, the variable would only be accessible to the method which has the variable within its block.




Local host3000




Is a loopback address which points to your machine.




Attribute vs column




An Attribute is for a model and a column is for a table in the database.




They differ in terminology because as they belong to a different context.




We say a model has certain attributes and a database column just defines the columns of a database. When that data belongs to a model it is called an attribute and when it belongs to database, it is called a column. 




Render is a new http request so you would lose your form content but render u would not.




Strong parameters




Params comes from the users browser when a page request is made. For an Http get request, the params are encoded in the url, the query string of the url. Or it could come from a form data in a post request.




Routes may also contain segments that are extracted from the url and put into the params.  Like for params[:id].




https://stackoverflow.com/questions/6885990/rails-params-explained











Conflicting modification on 2017年8月23日 20:35:31:


model controller etc naming rules, flow of creating an app




Rails is a framework written in Ruby that helps in building web applications. 




Ruby would be the raw materials of a house whereas, rails would be the frame of a house. 




Rails adheres to a strict RESTful routing pattern for the CRUD processes. 




Rails employs the philosophy of convention over configuration where most of the behind-the-scenes magic comes from the result of automation based on naming standards and common practices. 




When creating a rails app, a model should be made first. This is because everything else relies on these data as data is the base of an app. The controller exists to obtain data and the view exists to render data. Everything in an app is about serving and manipulating data so it makes sense to first build it.




rails technical sophistication examples are like making sure you are using the right gem versions, bundle install or bundle update, restarting local webszerver




A web application is a program that generates dynamic HTML for every single web request.  




Rails has a script called generator which makes the application development process much easier.




CRUD




RESTful routes for all of the controller actions. 




Create (new, create)

Read (index, show)

Update (edit, update)

Destroy(destroy)




The convention we have in Rails is that whenever we have a new page, we submit the form and it goes to a create page. The create page is where the form data gets checked against the validations and if it passes, saves into the database. If it doesn’t pass, we want to show the form again.




Gems




You could make features like paginations or login on your own but there are other Rails developers who have written code that does the job. In Rails, you could download snippets of code that you can use in your project and these snippets are called gems.




MVC




Browser sends a request and the web server receives that request and passes it onto the router. The router dispatched the request to a specific action on a controller. A controller is a Ruby class and an action is a Ruby method that we write to handle a request. A controller interacts with another Ruby class called a model to access data from a database model OR run business logic. The controller then passes the data to the view template. Then the view template uses HTML to display the data which is then sent back to the browser as a reponse.




Rails follows an MVC pattern where it uses models(classes), views(pages) and controllers(routing hub between external requests, internal processes and the ultimate output) to manage the request-response cycle.




When the browser makes a request to the web server, a route parses the request and passes it to the controller. The controller then calls the model to do some work. The controller takes the result of that work and finds the view, returns it back to the browser.




GET and POST request are both HTTP requests and they carry a header and a body. The header has info like the HTTP method and request URL. The GET request URL asks for what URL to receive an information FROM whereas, the POST url asks for what URL to send and information TO.




Migrations




-Migration is another part of the AR magic in which you don't have to use SQL to create a database table but run a Ruby script that tells Rails you want to create or modify your database.

-changing the structure of a database, new version of a database. You can use migrations to manage an entire database structure. Migrations are Ruby files that you create — to build and modify your applications database overtime. The migration file contains schemas. With migrations, you don’t have to manually manage updates to your database. When you want to make an update to the database, you make a migration file and execute the migration. The migration file is timestamped so it knows in which order the update to the database was made. 




Database migrations are used any time you need to change. Database migrations are actually Ruby classes and the change method is called when the migration is run. 




When you make a model, it doesn’t automatically go into your database. The database is the place you store data but it does not live within ruby or rails but in a storage unit. Default storage of Rails is SQLite3. Rails handles most of the data handling but now when it comes to adding a new model or updating a model. We update it using migration.




Your database is not included in other peoples application but you can pass on a migration file to other developers, making it easy to recreate your exact database by running the migration. 




You can also rollback migrations so you can go back to the previous state of your database.




-Information is stored in a DB. Think of a database as a bunch of interconnected spreadsheets, called database tables. 

-The generate migration command can be used to change the structure of a database or creating a new one. 

-migration is agnostic, it works on whatever the database is. You write a migration once and it runs on any database.




Models-models deal with the database as it handles passing information to and from the database. The model represents data and does nothing else. The model is a noun and the description of the thing. The model represents your applications data and rules for manipulating that data. Application is referred to as the state and the rules for manipulating this data is known as business logic. All changes to the application state must pass through the model layer. Models manage the interactions between your application and a corresponding database table. The bulk of your applications business logic(code that manipulates data) should be in the models. Each table in your database is represented by a class(model) in your application. Each row of that table is represented by an instance(object) of that class, each column is the attribute(property of an object) of an object. 




-The Active Record in Rails case is the model. The object class, the model in this case is mapped to the database table and the object instances are mapped to the table rows.




-Model represents data and does nothing else. Model is the data, controller manipulates the model and the view simply displays data. 




-Including attributes in the model command allows us to not have to edit the migration file. 




-When a model object is queried from the database, an ActiveRecord_relation object is returned and that objet has an each method equipped to it. So you can use the each method in the view to loop through the items in this object.




-schema shows the current database state which gets updated whenever a database migration is ran. 

-associations are relationships between multiple models in your application. 

-validations are rules to ensure that only valid data is stored in the database. Add validation rules to make sure that only good data makes it into your database.

-A model name should be a singular form and uppercase corresponding to its table name.

-models are built on top of a gem called ActiveRecord(AR is the M in MVC, the model itself) so you will see how your model inherits from the ActiveRecord::Base. The AR is an implementation of the object-relational mapping pattern. The ORM is the magic layer between an application and a database that transforms data in the from of objects into relational data that can be stored in the database.

-A rails model is a Ruby class that can manipulate database records. There are other ways to perform CRUD operations on database like SQL but the active record(model) does the job in Rails. 

-Since the model performs CRUD operations in the database, it should be given a description of every database column as below*




rails g model ModelName ColumnName:ColumnOneType ColumnTwoName:ColumnTwoType




-a model generates a migration file which describes the changes that we will be making to the database. Then we run




rails db:migrate 




to create the table and update the schema.




Your app should have one model for every different object type aka table. 




A model class exits to instantiate objects which has the same attributes. 




migrations allow you to easily manage your database. Since the database is different among developers, you can easily run the migration command to replicate the database of an application.




https://selftaughtcoders.com/from-idea-to-launch/lesson-15/managing-database-with-laravel-5-migrations/




Database design




A database is simply an organized way to store data. If we were thinking about a web app, a user may enter a web form and that data would become a record being added into the database.




It is important to work on database normalization which is a process that eliminates redundancy and organizes data efficiently. The key to avoiding duplicate information across tables is to make sure each table only describes one thing. If the books table includes detailed information about an author, we are storing that authors information redundantly, wherever her book appears.




All database handling is done in the model in Rails.




The rails way is to build your applications functionality and then add migrations to build up your database. 




ORM




Object relational mapping is an attempt to map the notion between an object and a relational database so they can talk to each other in an easier way.




Each table is a spreadsheet and the columns represents the table attributes. Each instance of data is represented by the rows.




Data in different sheets are connected with each other by referring to a column number aka foreign id.




To interact with the database, sql is used.




http://tech.lalitbhatt.net/2014/07/object-relationship-mapping-orm.html




Associations




#comments becomes a nested resource within articles. Nested resources captures hierarchical relationships,

#resources that are children of other resources

#Nested routes also allow you to reflect this relationship into your routing.




@article.comments allows one to retrieve all the comments belonging to that article as an array. 




Database seeding-rails db:seed inserts data in the table without having to go into the terminal console each time we go to a different environment.




Associations-AR associations describe the relationships between models. 




Views-generates HTML to be sent back to the browser. A views purpose is to display information which a controller action collected to the user in a human readable format. 




-ERB templates are used to insert ruby code into HTML files

-Helpers are methods that can be used within your views. 

-<% …%> is used to execute ruby and <%= … %> tags output Ruby code.




Router-determines which controller action to send the request to. Often, there is more than one route to each controller, and different routes can be served by different actions. Each actions purpose is to collect information to provide it to a view. 




The router is the doorman of your application. When an HTTP request arrives from a user’s browser, it needs to know which controller action(method inside the controller) should run. 




The router is basically just a matching service which looks at the HTTP verb and the URL that is being requested and matches it with the appropriate controller action that needs to be run.




Another thing that goes on when a request enters an application is that Rails grabs all the parameters that came in with the request and makes them available in a special hash called params which can be used for forms.




Interaction with the user always starts with how they send some specific information to the route whether it is a get or a put request.




Resources-builds a set of routes for your application.




Nested resource-When one resource belongs to another resource, you can add it as a nested resource. Lessons belonging to Courses.




resources :courses do

    resources :lessons

end




This tells Rails that lessons are only available inside courses.




Root




The most important route in a file is the root url where the users should be deposited when they land on the index url which is /.




root 'kittens#index' #kittens controller, index action. What ultimately gets rendered at the end of this index action becomes the root file.




The root route should be at the top of the file since it is the most popular and should be matched first. 




courses_path is a ruby helper method which is equivalent to the route such as /courses etc. You don't have to write things out explicitly.




So when you are redirecting to an index path, you can write down courses_path which will send a HTTP request to it with the updated index page. 




RESTful routes




REST-there are really only 7 different types of things that you usually want to do with an individual resource aka thing in your database or data model.




The URL(uniform resource locator) tell where the resource is located. You can invoke HTTP verbs on this URL to invoke the resource. Data responded back is the resource and form of the data is its representation whether it being JSON or XML.




A resource is everything which is accessible using a URL. A resource is an object with a type an associated data. It has methods like GET and PUTS which can operate on it.




Any information that can be named is a resource.




The REST architecture advocates that HTTP should be used in a way which it was envisioned. Lookups should use GET requests, PUT, POST and DELETE requests should be used for mutation, creation and deletion of data. 




There are basically seven types of CRUD actions you can do to a resource, or an object like a blog post or user , something that has its own database model. 




The model class is the object that performs the CRUD operations on the database. 




resources gives us access to all controller actions by pointing towards a controller resources :post




Controller-A controllers purpose is to receive specific requests for the application. Routing decides which controller receives which requests. An important distinction to make is that the controller is where the information is collected and the view simply displays that information. A controller is simply a Ruby class with methods like show and new that correspond with the various actions in your application. 




-without routing, you could not map a request to its appropriate controller action.




https://www.codeproject.com/Tips/573454/Routing-in-MVC




-an actions main purpose is to collect information to provide it to the view.




-controllers in an app inherits from an ApplicationController which in turn inherits from ActionController:Base.

-Instance variables are used to pass data from the controller to the view.

-controllers are lower case and plural




Params-represents part of a url used to request a page or values from a form.




As a beginner, it is important to understand what a param is and where its syntax comes from as well as what a strong parameter is. 




Params is a method that is accessible in a controller through a special hash named params. The syntax goes params[ ] and is the same as say fruits = {apple: “red", grape: “purple”} and it uses fruits[:grape] to get the value out of the grape key. When we do params[:id] in a Rails application controller, we are getting the value in the id. It is a method and it returns a hash of the requested parameters. Technically it is a method which returns a hash but we tend to call it a params hash. 




A parameter is a value that is passed into a function.




There are two possible params in a web application, one from a query string and another through HTML web forms.




Params comes from the users browser when a page request is made. For an Http get request, the params are encoded in the url, the query string of the url. Or it could come from a form data in a post request.




Routes may also contain segments that are extracted from the url and put into the params.  Like for params[:id].




<% form_for @user do |f| %>

名前：<%= f.text_field :name %>

年齢：<%= f.text_field :age %>

職業：<%= f.text_field :job %>

<% end %>




params[:user][:name] #=> 太郎

params[:user][:age] #=> 年齢

params[:user][:job] #=> 学生




Strong parameters are used to restrict which parameters to accept for attribute updates. This prevents from users to access sensitive model attributes. It is not smart to accept whatever is sent via the params hash but we should use a Strong Parameter and use the two methods require and permit. These methods help you declare which attributes you would like to accept. 




params.require(:modelname).permit(:attribute1, :attribute2)







REST(representational state transfer)-a client server software architecture. REST deals with the representation of resources, and resources correspond to models. In RESTful architectures, clients initiate requests to server. Servers process those requests and return responses to the clients. Within the scope a rails application, the server that processes requests and returns responses is the controller. The controller interacts with the client through a collection of common URLs and HTTP verbs. 




resources = model in the Rails context




The default RESTful actions are index, show, new, edit, create, update, destroy




GET request for a resource returns the data from the corresponding model

PATCH request updates the model with new information

DELETE request destroys the model

index displays a list of all resources,

new displays a form for creating a new resource,

edit action displays a form for editing and existing resource




Params-parameters are values passed into a function.




Two types of params are mostly used in web apps. First is params as part of a url. The second is through post data from forms.




Programming flow




Whenever you add a new feature, use the below process:



1.Generate models needed
2.Update database
3.Generate controllers needed
4.Add in URLs
5.Fill in models
6.Fill in controllers and views




Other




#post_params is an argument and a private method to the create method

def create

@post = Post.create(post_params)

end




private




def post_params  

  params.require(:post).permit(:image, :caption)

end




params is an instance of ActionController::Parameters, which provides methods such as require and permit. 




The require method ensures that a specific parameter is present, if not throws an error.




The permit method returns a copy of the parameters object, returning only the permitted keys and values. When creating a new active record model, only the permitted attributes are passed into the model. 




https://stackoverflow.com/questions/18424671/what-is-params-requireperson-permitname-age-doing-in-rails-4




redirect_to method




This method redirects the browser to the targeted parameter. 




Code flow




https://scotch.io/tutorials/build-a-blog-with-ruby-on-rails-part-1




create model




rails g model Post title:string body:text




#for every post created, we want to be able to add a title and a body of text. This should be saved to the database when the submit button is clicked. Thus, we will have a post table with a title and body column. 




migrate




rails db:migrate




#I assume that the db structure gets changed by this command




Instilling simple_form and bootstrap says




#Gemfile




gem 'simple_form', '~> 3.2'

gem 'bootstrap-sass', '~> 3.3’




run bundle install 




create posts controller rails g controller Posts




glossary




before_action-dry avoiding repeating same code




 before_action :find_post, only: [:edit, :update, :show, :delete]




def find_post

    @post = Post.find(params[:id])

end




render vs redirect




render is a normal page load. render is used to re-dsiplay the form with the same entry, when a model fails to save. 




redirect re-requests a URL. redirect should be used for POST requests such as create, update when you don’t want users to resubmit the request when its done which may lead to duplication. When a user refreshes or clicks the back button, a put request won’t be sent but it will be a get request. 




redirect_to will redirect the browser to a specified parameter. route helper takes the first column which gives you the name of the route. You can append the route name with a _path.




users GET    /users(.:format)          users#index

          POST   /users(.:format)          users#create

new_user GET    /users/new(.:format)      users#new

edit_user GET    /users/:id/edit(.:format) users#edit

     user GET    /users/:id(.:format)      users#show

          PUT    /users/:id(.:format)      users#update

          DELETE /users/:id(.:format)      users#destroy




route helpers are more dynamic than hard coding and is likely to sustain changes. Enhances readability. 




https://learn.co/lessons/rails-url-helpers-readme




https://stackoverflow.com/questions/8700759/using-rails-helpers-to-render-partials




render parameter





オプション 

説明 


:action 

他のアクションのテンプレートを表示 


:partial 

部分テンプレートを呼び出して表示 


:template 

テンプレートを指定して表示 


:layout 

レイアウトを指定 


:file 

ファイルを指定して表示 


:text 

任意のテキストを指定して表示 


:xml 

指定されたテキストを表示し、コンテンツタイプをapplication/xmlに設定 


:json 

指定されたテキストを表示し、コンテンツタイプをtext/x-jsonに設定 


:update 

ブロックで処理を行い表示 


:inline 

ビューとするソースコードを直接指定 


:nothing 

何も表示しない 


:status 

ステータスコードを制御 





params[:parametername]




gets the value that has been sent from a URL or value entered through a form. provides two methods:require and permit. 




partial-allows us to reuse layouts across multiple pages. Starts with an underscore symbol.




raw-outputs without escaping a string.




do and ends are code blocks




save method returns true when it is able to save to the database and returns false when unable like for a validation error. save method can be used for flow control. new creates an object but does not save it. create creates an object and saves it(new + save) but it will create an object even if it fails to save. 




the new method creates a new instance of a model




@post = Post.new




Post.new means “Hey Post model, we are going to make another one of you”




@post means to send the new model we created to the view.




@post now has the address to the instance model Post




the new method only saves to the memory but not to the database. Using the save method automatically runs sql code which saves the newly instantiated model to the db.




instance methods are called on upon instantiation of a object.




resources :posts #posts is an option that starts the controller name




setters are used to set an instance variable and a getter is used to receive the value of an instance variable. 




:presence :true validates whether attributes for validations present




SPA SSR React AWS Rails API SQL tuning OAuth2.0 i18n yamlキーが同じ　yamlで




When you enter localhost3000/books/new without a controller action defined, the error goes new action is not found. This shows how the path automatically goes to the controller action when it is requested by the user. 




The controller looks for a view by convention. The lists controller will look in the lists folder and the index action will look at the index.html.erb file.




render :new where :new stands for new.html.erb




routes prefix names are known as paths. A get request is made to the /lists/new URL which in turn maps to the lists#new controller action. The page rendered to the user through the new action will have a form included for a user to fill out. When the user submits the form, a POST request will be sent, mapped to the lists path and eventually goes to he lists#create action. The controller will process that request and the information will be saved. 




localhost3000 is a loopback address which points to your machine.




Article.all refers to the article model and uses the all class method which returns an array of all articles in the database.











Conflicting modification on 2017年7月3日 20:25:42:


Rails is a framework written in Ruby that helps in building web applications. 




Ruby would be the raw materials of a house whereas, rails would be the frame of a house. 




Rails adheres to a strict RESTful routing pattern for the CRUD processes. 




Rails employs the philosophy of convention over configuration where most of the behind-the-scenes magic comes from the result of automation based on naming standards and common practices. 




When creating a rails app, a model should be made first. This is because everything else relies on these data as data is the base of an app. The controller exists to obtain data and the view exists to render data. Everything in an app is about serving and manipulating data so it makes sense to first build it.




rails technical sophistication examples are like making sure you are using the right gem versions, bundle install or bundle update, restarting local webserver




A web application is a program that generates dynamic HTML for every single web request.  




Rails has a script called generator which makes the application development process much easier.




CRUD




RESTful routes for all of the controller actions. 




Create (new, create)

Read (index, show)

Update (edit, update)

Destroy(destroy)




The convention we have in Rails is that whenever we have a new page, we submit the form and it goes to a create page. The create page is where the form data gets checked against the validations and if it passes, saves into the database. If it doesn’t pass, we want to show the form again.




Gems




You could make features like paginations or login on your own but there are other Rails developers who have written code that does the job. In Rails, you could download snippets of code that you can use in your project and these snippets are called gems.




MVC




Browser sends a request and the web server receives that request and passes it onto the router. The router dispatched the request to a specific action on a controller. A controller is a Ruby class and an action is a Ruby method that we write to handle a request. A controller interacts with another Ruby class called model to access data from a database model OR run business logic. The controller then passes the data to the view template. Then the view template uses HTML to display the data which is then sent back to the browser as a reponse.




Rails follows an MVC pattern where it uses models(classes), views(pages) and controllers(routing hub between external requests, internal processes and the ultimate output) to manage the request-response cycle.




When the browser makes a request to the web server, a route parses the request and passes it to the controller. The controller then calls the model to do some work. The controller takes the result of that work and finds the view, returns it back to the browser.




Migrations




-changing the structure of a database, new version of a database. You can use migrations to manage an entire database structure. Migrations are Ruby files that you create — to build and modify your applications database overtime. The migration file contains schemas. With migrations, you don’t have to manually manage updates to your database. When you want to make an update to the database, you make a migration file and execute the migration. The migration file is timestamped so it knows in which order the update to the database was made. 




Database migrations are used any time you need to change. Database migrations are actually Ruby classes and the change method is called when the migration is run. 




When you make a model, it doesn’t automatically go into your database. The database is the place you store data but it does not live within ruby or rails but in a storage unit. Default storage of Rails is SQLite3. Rails handles most of the data handling but now when it comes to adding a new model or updating a model. We update it using migration.




Your database is not included in other peoples application but you can pass on a migration file to other developers, making it easy to recreate your exact database by running the migration. 




You can also rollback migrations so you can go back to the previous state of your database.




-Information is stored in a DB. Think of a database as a bunch of interconnected spreadsheets, called database tables. 

-The generate migration command can be used to change the structure of a database or creating a new one. 

-migration is agnostic, it works on whatever the database is. You write a migration once and it runs on any database.




Models-models deal with the database as it handles passing information to and from the database. The model represents data and does nothing else. The model is a noun and the description of the thing. The model represents your applications data and rules for manipulating that data. Application is referred to as the state and the rules for manipulating this data is known as business logic. All changes to the application state must pass through the model layer. Models manage the interactions between your application and a corresponding database table. The bulk of your applications business logic(code that manipulates data) should be in the models. Each table in your database is represented by a class(model) in your application. Each row of that table is represented by an instance(object) of that class, each column is the attribute(property of an object) of an object. 




-schema shows the current database state which gets updated whenever a database migration is ran. 

-associations are relationships between multiple models in your application. 

-validations are rules to ensure that only valid data is stored in the database. Add validation rules to make sure that only good data makes it into your database.

-A model name should be a singular form and uppercase corresponding to its table name.

-models are built on top of a gem called ActiveRecord(AR is the M in MVC, the model itself) so you will see how your model inherits from the ActiveRecord::Base. The AR is an implementation of the object-relational mapping pattern. The ORM is the magic layer between an application and a database that transforms data in the from of objects into relational data that can be stored in the database.

-A rails model is a Ruby class that can manipulate database records. There are other ways to perform CRUD operations on database like SQL but the active record(model) does the job in Rails. 

-Since the model performs CRUD operations in the database, it should be given a description of every database column as below*




AR basics




Data is the foundation of web apps. AR is the interface between your database and web app. AR lets you retrieve and modify with the data in a database as it were a ruby object. So instead of establishing a connection with a database, querying data and converting it into an array, you can do User.all and get objects.




Relationship between Rails and a database. You want to store information about your users, you create a user table. You want to be able to access that information from your application so you create a model called User. One table corresponds with one model.




With AR, you can create an object that represents a row in your database table.




-A model class reps a table and the instantiated object reps the row. An object wraps the row in a database means that instead of directly manipulating the row in a database table, you manipulate the object that corresponds to that row. 




strong parameter is used to create an object and the key that goes in the require argument is the model name and the permit is what are allowed to go in as the value for the attribute.




https://www.theodinproject.com/courses/ruby-on-rails/lessons/active-record-basics




rails g model ModelName ColumnName:ColumnOneType ColumnTwoName:ColumnTwoType




-a model generates a migration file which describes the changes that we will be making to the database. Then we run




rails db:migrate 




to create the table and update the schema.




Your app should have one model for every different object type aka table. 




Associations




#comments becomes a nested resource within articles. Nested resources captures hierarchical relationships,

#resources that are children of other resources

#Nested routes also allow you to reflect this relationship into your routing.




@article.comments allows one to retrieve all the comments belonging to that article as an array. 




Devise-Devise is a gem built on top of warden where warden is in charge of cookie handling and where Devise is in charge of methods, controllers, classes, view etc.




Database seeding-rails db:seed inserts data in the table without having to go into the terminal console each time we go to a different environment.




Associations-AR associations describe the relationships between models. 




Views-generates HTML to be sent back to the browser. A views purpose is to display information which a controller action collected to the user in a human readable format. 




-ERB templates are used to insert ruby code into HTML files

-Helpers are methods that can be used within your views. 

-<% …%> is used to execute ruby and <%= … %> tags output Ruby code.




Router-determines which controller action to send the request to. Often, there is more than one route to each controller, and different routes can be served by different actions. Each actions purpose is to collect information to provide it to a view. 




The router is the doorman of your application. When an HTTP request arrives from a user’s browser, it needs to know which controller action(method inside the controller) should run. 




The router is basically just a matching service which looks at the HTTP verb and the URL that is being requested and matches it with the appropriate controller action that needs to be run.




Another thing that goes on when a request enters an application is that Rails grabs all the parameters that came in with the request and makes them available in a special hash called params which can be used for forms.




Interaction with the user always starts with how they send some specific information to the route whether it is a get or a put request.




Resources-builds a set of routes for your application.




Nested resource-When one resource belongs to another resource, you can add it as a nested resource. Lessons belonging to Courses.




resources :courses do

    resources :lessons

end




This tells Rails that lessons are only available inside courses.




Root




The most important route in a file is the root url where the users should be deposited when they land on the index url which is /.




root 'kittens#index' #kittens controller, index action. What ultimately gets rendered at the end of this index action becomes the root file.




The root route should be at the top of the file since it is the most popular and should be matched first. 




courses_path is a ruby helper method which is equivalent to the route such as /courses etc. You don't have to write things out explicitly.




So when you are redirecting to an index path, you can write down courses_path which will send a HTTP request to it with the updated index page. 




RESTful routes




There are basically seven types of CRUD actions you can do to a resource, or an object like a blog post or user , something that has its own database model. 




The model class is the object that performs the CRUD operations on the database. 




resources gives us access to all controller actions by pointing towards a controller resources :post




Controller-A controllers purpose is to receive specific requests for the application. Routing decides which controller receives which requests. An important distinction to make is that the controller is where the information is collected and the view simply displays that information. A controller is simply a Ruby class with methods like show and new that correspond with the various actions in your application. 




-controllers in an app inherits from an ApplicationController which in turn inherits from ActionController:Base.

-Instance variables are used to pass data from the controller to the view.

-controllers are lower case and plural




Params-represents part of a url used to request a page or values from a form.




Params are accessible in a controller through a special hash named params.




A parameter is a value that is passed into a function.




Strong parameters are used to restrict which parameters to accept for attribute updates. This prevents from users to access sensitive model attributes.




REST(representational state transfer)-a client server software architecture. REST deals with the representation of resources, and resources correspond to models. In RESTful architectures, clients initiate requests to server. Servers process those requests and return responses to the clients. Within the scope a rails application, the server that processes requests and returns responses is the controller. The controller interacts with the client through a collection of common URLs and HTTP verbs. 




resources = model in the Rails context




The default RESTful actions are index, show, new, edit, create, update, destroy




GET request for a resource returns the data from the corresponding model

PATCH request updates the model with new information

DELETE request destroys the model

index displays a list of all resources,

new displays a form for creating a new resource,

edit action displays a form for editing and existing resource




Params-parameters are values passed into a function.




Two types of params are mostly used in web apps. First is params as part of a url. The second is through post data from forms.




Programming flow




Whenever you add a new feature, use the below process:



1.Generate models needed
2.Update database
3.Generate controllers needed
4.Add in URLs
5.Fill in models
6.Fill in controllers and views




Other




#post_params is an argument and a private method to the create method

def create

@post = Post.create(post_params)

end




private




def post_params  

  params.require(:post).permit(:image, :caption)

end




params is an instance of ActionController::Parameters, which provides methods such as require and permit. 




The require method ensures that a specific parameter is present, if not throws an error.




The permit method returns a copy of the parameters object, returning only the permitted keys and values. When creating a new active record model, only the permitted attributes are passed into the model. 




https://stackoverflow.com/questions/18424671/what-is-params-requireperson-permitname-age-doing-in-rails-4




redirect_to method




This method redirects the browser to the targeted parameter. 




Code flow




https://scotch.io/tutorials/build-a-blog-with-ruby-on-rails-part-1




create model




rails g model Post title:string body:text




#for every post created, we want to be able to add a title and a body of text. This should be saved to the database when the submit button is clicked. Thus, we will have a post table with a title and body column. 




migrate




rails db:migrate




#I assume that the db structure gets changed by this command




Instilling simple_form and bootstrap says




#Gemfile




gem 'simple_form', '~> 3.2'

gem 'bootstrap-sass', '~> 3.3’




run bundle install 




create posts controller rails g controller Posts




glossary




before_action-dry avoiding repeating same code




 before_action :find_post, only: [:edit, :update, :show, :delete]




def find_post

    @post = Post.find(params[:id])

end




render vs redirect




render is a normal page load. render is used to re-dsiplay the form with the same entry, when a model fails to save. 




redirect re-requests a URL. redirect should be used for POST requests such as create, update when you don’t want users to resubmit the request when its done which may lead to duplication. When a user refreshes or clicks the back button, a put request won’t be sent but it will be a get request. 




redirect_to will redirect the browser to a specified parameter. route helper takes the first column which gives you the name of the route. You can append the route name with a _path.




users GET    /users(.:format)          users#index

          POST   /users(.:format)          users#create

new_user GET    /users/new(.:format)      users#new

edit_user GET    /users/:id/edit(.:format) users#edit

     user GET    /users/:id(.:format)      users#show

          PUT    /users/:id(.:format)      users#update

          DELETE /users/:id(.:format)      users#destroy




route helpers are more dynamic than hard coding and is likely to sustain changes. Enhances readability. 




https://learn.co/lessons/rails-url-helpers-readme




https://stackoverflow.com/questions/8700759/using-rails-helpers-to-render-partials




render parameter





オプション 

説明 


:action 

他のアクションのテンプレートを表示 


:partial 

部分テンプレートを呼び出して表示 


:template 

テンプレートを指定して表示 


:layout 

レイアウトを指定 


:file 

ファイルを指定して表示 


:text 

任意のテキストを指定して表示 


:xml 

指定されたテキストを表示し、コンテンツタイプをapplication/xmlに設定 


:json 

指定されたテキストを表示し、コンテンツタイプをtext/x-jsonに設定 


:update 

ブロックで処理を行い表示 


:inline 

ビューとするソースコードを直接指定 


:nothing 

何も表示しない 


:status 

ステータスコードを制御 





params[:parametername]




gets the value that has been sent from a URL or value entered through a form. provides two methods:require and permit. 




partial-allows us to reuse layouts across multiple pages. Starts with an underscore symbol.




raw-outputs without escaping a string.




do and ends are code blocks




save method returns true when it is able to save to the database and returns false when unable like for a validation error. save method can be used for flow control. new creates an object but does not save it. create creates an object and saves it(new + save) but it will create an object even if it fails to save. 




the new method creates a new instance of a model




@post = Post.new




Post.new means “Hey Post model, we are going to make another one of you”




@post means to send the new model we created to the view.




@post now has the address to the instance model Post




the new method only saves to the memory but not to the database. Using the save method automatically runs sql code which saves the newly instantiated model to the db.




instance methods are called on upon instantiation of a object.




resources :posts #posts is an option that starts the controller name




setters are used to set an instance variable and a getter is used to receive the value of an instance variable. 




:presence :true validates whether attributes for validations present




SPA SSR React AWS Rails API SQL tuning OAuth2.0 i18n yamlキーが同じ　yamlで




When you enter localhost3000/books/new without a controller action defined, the error goes new action is not found. This shows how the path automatically goes to the controller action when it is requested by the user. 




The controller looks for a view by convention. The lists controller will look in the lists folder and the index action will look at the index.html.erb file.




render :new where :new stands for new.html.erb




routes prefix names are known as paths. A get request is made to the /lists/new URL which in turn maps to the lists#new controller action. The page rendered to the user through the new action will have a form included for a user to fill out. When the user submits the form, a POST request will be sent, mapped to the lists path and eventually goes to he lists#create action. The controller will process that request and the information will be saved. 




localhost3000 is a loopback address which points to your machine.




Article.all refers to the article model and uses the all class method which returns an array of all



1.We’ll name the second private method “find_post”. It is used to extract from the hash of parameters sent by URL from the client browser the “:id” value, and then look into the “posts” database (corresponding to the “Post” Model) for the post with that “id”. This post object is then returned in the “@post”, which is called an instance variable (because of the “@”) and is now available in our “views”, as opposed to a local variable.
2.


Our “show” action is meant to show the selected post. From the params in the URL, the controller will direct to the right post in the database. 




if @post.save

          redirect_to @post, notice: “The post was created!”

     else




#we redirect to the post that was made




The Rails convention states that by default, the Posts controller will automatically look for and render views with file names corresponding to our Posts actions names, without any need for explicit mention at the end of the controller action. For instance, the Posts#index action will automatically look for a index.html.erb template in the controller’s view path app/views/posts/ and render it. 




Again, Rails has conventions. Whenever we have a new page, we submit the form and it goes to a create page. 




Why we instantiate an object in the new action-the new action needs to instantiate an object because the action renders a form. Right, its an action that renders the form where you can create a new whatever. But we are using a form_for which needs the instantiated object to render that form. Without the instantiation, the form cannot be created. 




Instance variables 




We use the @symbol for a variable to be an instance variable which gives the view access to this variable. Without he @ symbol, the variable would only be accessible to the method which has the variable within its block.




Local host3000




Is a loopback address which points to your machine.




Attribute vs column




An Attribute is for a model and a column is for a table in the database.




They differ in terminology because as they belong to a different context.




We say a model has certain attributes and a database column just defines the columns of a database. When that data belongs to a model it is called an attribute and when it belongs to database, it is called a column. 




Render is a new http request so you would lose your form content but render u would not.




fat model skinny controller




too much debate on this subject but for a simple CRUD app, we cant really use this concept since not much business logic exist.




Application logic vs business logic




Application logic manages data. The business logic should be placed in the model and we should be aiming for fat models and skinny controllers.




https://www.bennadel.com/blog/2436-what-the-heck-is-business-logic-anyway.htm







詳細な流れ




ウエブサーバーとアップサーバーの違い




ウエブサーバーが最初にユーザーからあなたのサイトに対するリクエストを受け取り、それをレイルズアプリに渡すかどうかを決める。代表的なウエブサーバーはnginxとapacheとなる。例えば、リクエストがhtml、static pageに対するのであれば、レイルズがそのリクエストを見る事がないでしょう。ウエブサーバーだけがリクエストを管理する事が、そっちの方が早いですし。




もし、レイルズがリクエストをさばく必要があるのなら、そのリクエストはレイルズに渡されるわけです。




アップサーバーがレイルズを走らせているのです。アップサーバーがコードを読み込み、メモリーに保存するわけです。アップサーバーがウエブサーバーからリクエストを受け取ると、それをレイルズアプリに投げる。リクエストのさばきを終えたら、アップサーバーがウエブサーバーにリクエストを返しウエブサーバーがユーザーにリクエストを返す。




開発のフェーズでは、ウエブサーバーなしに、アップサーバーだけで開発を進める事が出来る。本番環境では、ウエブサーバーをアップサーバーの前に立てがち、早くなるし、複数のリクエストに対応できる。




もちろん、ウエブサーバーとアップサーバーがオールインワンのソフトウェアもあるが、柔軟性に欠けがち。




ラックによってレイルズとアップサーバーはコミュニケーションを取る事が出来る。




nginx->unicorn->rack->rails->router->controller->rack->unicorn->nginx->ブラウザ







https://www.justinweiss.com/articles/a-web-server-vs-an-app-server/







さらに詳細




ウエブサーバーがHTTP リクエストを受け取った時、そのリクエストをハッシュ化し、ラックを呼び出す。ラックとは、リクエストを引数として受け取り、レスポンスとして配列を返すオブジェクトである。最終的なレスポンスをウエブサーバーに返し、ブラウザに渡される。







https://www.rubypigeon.com/posts/examining-internals-of-rails-request-response-cycle/


