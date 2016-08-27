# Polymorphic Association of Comment Model



In rails framework, ActiveRecord is built-in as ORM . And also, a specific model can be associated into any type of models. In this walkthrough, you can confirm the usage of polymorphic association step by step.



> **Requirements** : Gemfile
>
> ```ruby
> gem 'bootstrap', '~> 4.0.0.alpha3.1'
> gem 'simple_form'
> gem 'jquery-ui-rails'
>
> source 'https://rails-assets.org' do
>   gem 'rails-assets-tether', '>= 1.1.0'
> end
> ```



## 1. Define Comment Model for Polymorphic

1.   Generate `Comment` model for polymorphic association

2.   Declare has_many association in associated model class using `as: :commentable` option

3.   Define a nested resource routing for comments and their associated resources

     ​



## 2. Define A Controller

1. Generate `comments` controller 

2. Add actions, e.g. create, edit, update, destroy

3. Define `set_commentable` method for before_action

   ```ruby
   def set_commentable
     commentable_type, commentable_id = request.path.split("/")[1,2]
     @commentable = commentable_type.singularize.classify.constantize.find(commentable_id)
   end
   ```

4. Define `set_comment` method for before_action

5. Define `comment_params` method for strong parameters

   ​



## 3. Compose Comment Frame in View Template

1. Add a `div` tag with CSS class `comments_container` in the `show` action view template of associated resource as follows:

   ```erb
   <div class="comment-contrainer">
     <%= render "comments/comment-contrainer", commentable: @post %>
   </div>
   ```

2. Create the partial template `views/comments/_comment-contrainer.html.erb` and fill up as follows:

   ```erb
   <h3>Comments <small id="<%= commentable.model_name.route_key %>_<%= commentable.id %>_comments_size"><%= commentable.comments.size %></small></h3>
   <ul id="<%= commentable.model_name.route_key %>_<%= commentable.id %>_comments" class="comments">
     <% if commentable.comments.any? %>
       <%= render commentable.comments %>
     <% else %>
       <li>댓글이 없음.</li>
     <% end %>
   </ul>
   <div id="<%= commentable.model_name.route_key %>_<%= commentable.id %>_comment_form" class="comment_form">
     <%= render "comments/form", comment: commentable.comments.build %>
   </div>
   ```

3. In this context, you need to create two additional partial template view files: 

   1. `views/comments/_comment.html.erb`

      ```erb
      <li id="comment_<%= comment.id %>" class='comment'>
        <div class="content_of_comment">
          <%= comment.content %>
        </div>
        <div class="status_of_comment">
          <%= link_to "수정", edit_polymorphic_url([comment.commentable, comment]), id: "comment_#{comment.id}_edit", data:{ "comment-id": comment.id }, remote: true %>
          <%= link_to '삭제', [comment.commentable, comment], method: :delete, data: { confirm: "Are you sure?"}, remote: true %>
        </div>
      </li>
      ```

   2. `views/comments/_form.html.erb`

      ```erb
      <%= simple_form_for [comment.commentable, comment], remote: true do | f | %>
        <%= f.input :content, as: :text, label: false, input_html: { rows: 5, data:{ "comment-id": comment.persisted? ? comment.id : 'new' } } %>
        <span id='counter_<%= comment.persisted? ? comment.id : 'new' %>'>255자까지 입력할 수 있음.</span>
        <%= link_to "Close", "", data:{'comment-id': comment.id }, class: 'close_button btn btn-outline-primary pull-xs-right', style: 'margin-left: .5em' if comment.persisted? %>
        <%= f.button :submit, class: 'btn btn-outline-primary pull-xs-right' %>
        <div class='clearfix'></div>
      <% end %>
      ```




## 4. Create Action JS files

###     1) create.js.erb

```erb
<% if @comment.errors.size.zero? %>
  <% if @commentable.comments.size > 1 %>
    $("#commentable_<%= @commentable.id %>_comments").append("<%=j render(@comment) %>");
  <% else %>
    $("#commentable_<%= @commentable.id %>_comments").html("<%=j render(@comment) %>");
  <% end %>
  $("#comment_<%= @comment.id %>").hide().slideDown().effect( "highlight", {color:"#87dbff"}, 3000 );
  $("#commentable_<%= @commentable.id %>_comments_size").text("<%= @commentable.comments.size %>").effect("highlight", {}, 3000);
  $("#counter_new").text('255자까지 입력할 수 있음.');
  $("#commentable_<%= @commentable.id %>_comment_form form")[0].reset();
<% else %>
  console.log("validation errors : <%= @comment.errors.size %>")
  $("#commentable_<%= @commentable.id %>_comment_form").prepend("<div id='comment_flash_message' class='alert alert-danger'><%= @comment.errors.values.join(', ') %></div>");
  $("#comment_flash_message").delay(800).slideUp('slow');
<% end %>
```

###     2) destroy.js.erb

```erb
$("#comment_<%= @comment.id %>").slideUp();
$("#commentable_<%= @commentable.id %>_comments_size").text("<%= @commentable.comments.size %>").effect("highlight", {}, 3000);
```

###     3) edit.js.erb

```erb
$("#comment_<%= @comment.id %> .status_of_comment").append("<%=j render('comments/form', comment: @comment ) %>");
$("#comment_<%= @comment.id %> form").hide().slideDown();
$("#comment_<%= @comment.id %>_edit").hide();
$('#comment_<%= @comment.id %> .comment_content textarea').trigger('keyup');
```

###     4) updated.js.erb

```erb
<% if @comment.errors.size.zero? %>
  $("#comments_count_of_<%= @commentable.model_name.route_key %>_<%= @commentable.id %>").html("<%= @commentable.comments.size %>")
  $("#comment_<%= @comment.id %>").replaceWith("<%=j render @comment %>");
  $("#comment_<%= @comment.id %>").effect( "highlight", {color:"#cdff7c"}, 3000 );
  $("#<%= @commentable.model_name.route_key %>_<%= @commentable.id %>_comment_form form")[0].reset();
  $("#comment_<%= @comment.id %>_edit").show();
<% else %>
  console.log("validation errors : <%= @comment.errors.size %>")
  $("#comment_<%= @comment.id %> form").prepend("<div id='comment_flash_message' class='alert alert-danger'><%= @comment.errors.values.join(', ') %></div>");
  $("#comment_flash_message").delay(800).slideUp('slow');  
<% end %>
```



## 5. Stylesheets, SCSS

1.   application.scss

     ```scss
     @import "bootstrap";
     @import "jquery-ui";
     @import "posts";
     @import "comments";
     ```


2.   comments.scss

     ```scss
     .comment-container {
       margin-bottom: 1em;
       h3 {
         margin-bottom: 1em;
       }
       ul.comments {
         list-style-type: none;
         padding-left:0;
         margin-bottom: 1em;
         li:only-child {
           border-radius: 5px;
         }
         li.comment {
           margin-bottom: 1em;
           .content_of_comment {
             border: 1px solid #eaeaea;
             border-bottom: 0;
             border-radius: 5px 5px 0 0;
             padding: 1em;
           }
           .status_of_comment {
             border: 1px solid #eaeaea;
             border-radius: 0 0 5px 5px;
             padding: 1em;
             background-color: #eeeeee;
           }
         }
         .comment .simple_form {
           margin-top:.5em;
           margin-bottom: 0;
         }
       }
       .simple_form {
         margin-bottom: 1em;
       }
     }
     ```

3.   posts.scss

     ```scss
     .form-actions {
       border-top: 1px solid #ccc;
       background-color: #eaeaea;
       padding: 1em;
       margin-bottom: 2em;
     }
     ```

     ​

## 6. Javascript and Coffeescript

1.   application.js

     ```javascript
     //= require jquery
     //= require tether
     //= require bootstrap-sprockets
     //= require jquery-ui
     //= require jquery_ujs
     //= require turbolinks
     //= require_tree .
     ```

2.   comments.coffee

     ```coffeescript
     $(document).on 'keyup', '.comment_content textarea', (e) ->
       comment_id = $(this).data("comment-id")
       console.log comment_id
       counter = $("#counter_#{comment_id}")
       charsRemaining = 255 - ($(this).val().length)
       counter.text "남은 글자 수 : #{charsRemaining}"
       counter.css 'color', if charsRemaining < 0 then 'red' else 'black'
       return

     $(document).on "click", '.close_button', (e) ->
       e.preventDefault()
       comment_id = $(this).data("comment-id")
       $("#comment_#{comment_id}_edit").show();
       $(this).closest('form').slideUp ->
         $(this).remove()
       return
     ```

