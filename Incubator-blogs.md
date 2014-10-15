Starting in Fall 2014, we are asking Incubator participants to write a short blog post each Incubator day. These posts are then automatically migrated to a combined Incubator blog here: <http://uwdatascienceincubator.wordpress.com>

# Setup
On October 2, Bill Howe (@billhowe) gave instructions for setting up blogs using the built-in GitHub pages and Jekyll platform.

# Automatic migration and details
On October 16, Daniel Halperin (@dhalperi) set up the combined blog with migration using [If This, Then That](http://ifttt.com) triggers and actions. Here are some instructions:

### This afternoon, I set up automatic posting from:

* Andy's blog (all posts with the word `kbmod`)
* Andrew W's blog (all posts)
* Carlos' blog (all posts)
* Emily's blog (all posts with the word `incubator`)
* my blog (all posts tagged incubator)

### Some things we learned setting this up today:

1. **Poole settings**: in your `_config.yml` file, you need to make some changes:
    * see Emily's file: <https://github.com/ekgade/ekgade.github.io/blob/master/_config.yml>
    * basically fix: `title`, `tagline`, `url`, `author.name`, `author.title` and remove the irrelevant stuff

2. IFTTT (the thing that automatically moves posts from your blog to Wordpress) does not automatically move old posts -- we have to move them manually. (Thus, please let us know as soon as you set up your blog and preferably before you make your first post, because otherwise we have to copy and paste them....)

3. If you edit posts, they will likely show up as duplicates on Wordpress. (This is fine and just FYI. If this happens and you want us to remove the old version, let one of us know).

4. The **most important one**. Jekyll/Poole does not have tags, so you need to decide now whether you want the blog to be "incubator-only" or whether you might use it for many purposes.
    * *If incubator-only*, that means that I will set it up to automatically pull all posts you write. This may or may not be desirable to you.
    * If *many purposes*, then I will need to filter posts based on keyword. Since Andy has his own blog already, I am pulling in only posts that match `kbmod`. Since Emily might want to use her blog more generally, we decided to pull in only posts matching `incubator`. This is easy, just means they need to remember to include those keywords in every relevant post!
    * Some blog platforms have tags -- if you pick one of these, the easy solution is to have a feed just for posts tagged incubator. (Jekyll/Poole does not, so this is only an option for users who want more control/hassle).

        (Aside: "control" and "hassle" are usually synonyms when computer folks use them ;).