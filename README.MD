HOW WEBSITES  / WEB APPS WORK
front end - client side - what users see
middlewares/microservices - manage request from the front end and transmit it the responses backend back to the frontend
back end - server side - background  process
## front END STACK (HTML , CSS , BOOTSTRAP)
## WHAT IS HTML ? hyper text markup language
- syntax : HTML SYNTAX = HTML Tags
<>::opening tag
content
</>:: closing tag
<p>lincoln</P>

## HTML  ELEMNTS - ATTRIBUTES , TYPES OF ELEMENTS
- HTML ELEMENTS :: This rely more information about the element
=two types a. Utility attributes : applicable to any element
           b. Specific attributes : applicable only to specific elements
<> content </> : attributes are written on the opening tag
</. self enclosing : attributes written immediately after tag name
 <p id=""> utility attributes </p>
    ##TYPES OF HTML ELEMENTS
    Inline elements : occupy space needed by the element content
    - Block level elements : occupy the entire row from the right to the left
## CSS - CASCADING STYLESHEETS -style HTML elements
css syntax
selector {
    styling_property : value;
}
### HOW TO WRITE CSS
-Inline styling : using of style atrribute in HTML tag
<p style="color red;">Lincoln </p>
- internal css : use html element <style></style>
to write basically html + css in the same script
### styling using the id attribute selector
#idname{
    styling property: value;
}
###LAYOUT TECHNIQUES IN HTML
### DIV Element
 A div indicates a partion/section


 ### CSS GRID
 Grid system allows us to span columns according to the sections in our designs.
 16 columns - blank screen
 <body>  
 <div>
 </div>
 ### CSS
 1.Inline = use the style attribute
 2.Extenal = writing css in its own file
  ### BOOTSRAP = GRID
  ### GITHUB
  version control system utilizing the git tech
  ### steps to saving work
  1.Create the project repo. on github
  2.One time credential management command to make our termminal identify us
  
  Connection to the remote origin git remote  
  5.Check the files status
  red: files are not ready
  green: files are okay
  git add . - track all files
  git ADD LAYOUT HTML

  7.Commit stage
  git commit -m ""write a commit message"
  Push the project : uploading the current project to github ensure you have token
  git push -u origin master - here master references a branch
