## Simple Form

Simple Form provides much easier form integration for Rails. Install the gem by adding

    gem 'simple_form'

to the Gemfile, then run

    bundle install

Now, navigate to the "app/views/recipes/_form.html.erb" file created by the Recipe scaffold. We can remove all of the current text that exists and replace it with a much simpler and cleaner code.

    <%= simple_form_for(recipe) do |form| %>
      <%= form.input :title %>
      <%= form.input :ingredients %>
      <%= form.input :directions %>
      <%= form.input :image, as: :file %>
      <%= form.button :submit %>
    <% end %>

