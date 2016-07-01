*Fancytree Avenue.*

### Who Is Using Fancytree

> Feel free to add your favorite projects here.

<!--
NOTE: icon max width/height should be 200px.
-->

<table>
  <tr>
    <td>
      <a href="http://blogory.org/">
        <img src="http://blogory.org/image/index" width="200px" height="188px">
      </a>
    </td>
    <td>
<h4><a href="http://blogory.org/">Blogory.org</a></h4>
<p>
  <b>Author:</b> Christopher Lozinski
</p><p>
Blogory.org/python is the world's largest Python directory.  Soon it will be the world's largest iPHone Directory.  Blogory is a curated directory (ontology) of links, youtube videos, blog postings and categories. It is organized as a tree, and uses FancyTree to manage and display the tree. 
</p>
<p> I am struggling with the issue of which part of the software to release.  I have made a lot of changes, it would be a lot of work to release this softwre, so I am posting here to start a conversation. If you are interested in what I have done, let me know. 
</p>
<p>How is Blogory using FancyTree?  My server is a tree of Python objects, each at their own URL.  This is called Object PUblishing.  I download the tree metadata to FancyTree, the user can explore the tree client side, or search the tree.  Currently I download the HTML for the given node on the tree, and in the background download the json for the whole tree.  It only takes a second or two two download 2000 objects.  When they are downloaded, I switch from static HTML to fancytree.  The user never notices.   
</p>
<p>
The first interesting change I have made is in search.  If you type multiple words in the search box, it checks every fancytree node object to see if both of those words match the text.  I like this approach better than the experimental fancytree filter.  I could share this.  My problem is that it is a lot of work to release it, and no perceived benefit.  If you are interested talk to me, maybe you can motivate me. 
</p>
<p>
Currently I download about 2000 objects,  but as the size climbs, I worry about the user experience.  Let me tell you what I am planning on doing. Remember right now I download static HTML, and replace it with a fancytree, once the data is loaded.  I want to switch to a more typical fancytree usage.  As a user opens one level of the tree, the next level of the tree is loaded, giving instantaneous response.  But in the meantime the rest of the tree is being downloaded using callbacks.  So I have to integrate lazy loading, along with loading the whole tree.  Basically check if each object has already been created before creating it.  Not that hard to do.</p>
<p>
The harder thing to do is to integrate search with downloading the whole tree.  As each node is downloaded, I have to run the search against it to see if it should get displayed and the tree counts updated.  
</p>
<p>
Thanks for letting me write about this here.  No one else would understand or care.  Writing clears my thinking.
</p>

<p>
Right now the server and client only represent trees.  Actually knowlege is a graph.  Nodes can be in two different locations.  I hope to implement this in the future, but have not done so yet. 
</p>

    </td>
  </tr>
</table>
