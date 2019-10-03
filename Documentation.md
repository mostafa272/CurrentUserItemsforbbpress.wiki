Welcome to Current User Items for bbpress documentation page.

Here, I will explain different setting parameters of this plugin.                     
                               
### Topics shortcode [cuibbp_topic] parameters:                     
Place [cuibbp_topic] in Wordpress posts/pages (or other contents support shortcode)                    

  - **forum_id :** You can set a list of forum ids to show topics from specific forums. Separate each id with ,
  - **show_forum:** Assign 1 if you like to show the forum of topic.
  - **show_date:** Assign 1 if you like to display date of topic.
  - **show_status:** Assign 1 if you like to show status of topic.
  - **only_open:** If set 1, it will show open topics only.
  - **item_limit:** The number of topics.
  - **word_limit:** Limit the length of topic description. (number of displaying words)
  - **forum_limit:** Limit the length of forum title. (number of displaying words)
  - **title_limit:** Limit the length of topic title. (number of displaying words)

  example: [cuibbp_topic forum_id="120,122,125" word_limit="30"  show_date="0" show_status="1"]

### Replies shortcode [cuibbp_reply] parameters:                      
Place [cuibbp_reply in Wordpress posts/pages (or other contents support shortcode)

  - **show_topic:** Assign 1 if you like to show the topic of reply.
  - **show_date:** Assign 1 if you like to display date of reply.
  - **item_limit:** The number of replies.
  - **word_limit:** Limit the length of reply description. (number of displaying words)
  - **topic_limit:** Limit the length of topic title. (number of displaying words)

  example:  [cuibbp_reply show_date="0" item_limit="10" topic_limit="4"]

### bbpress topics for current user widget parameters:

  - **Title:** Displaying title for widget.
  - **Class:** CSS class for styling.
  - **Selected forums:** If you like to show topics from specific forums, select them.
  - **Show forum:** Select this option if you want to show forum of topic.
  - **Limit description length:** Limit the length of topic description(number of displaying words)
  - **Number of topics:** How many topics are shown per request.
  - **Limit the length of forum title:** determine the length of forum title
  - **Limit the length of topic title:** determine the length of topic title
  - **Show open topics only:** Select this option if you like to show open topics only
  - **Show status**
  - **Show date**                        
                               
![](https://github.com/mostafa272/CurrentUserItemsforbbpress/blob/master/topic_1.png)                             
![](https://github.com/mostafa272/CurrentUserItemsforbbpress/blob/master/topic_2.png)

### bbpress replies for current user widget parameters:

  - **Title:** Displaying title for widget.
  - **Class:** CSS class for styling.
  - **Show topic:** Select this option if you want to show topic of reply.
  - **Limit description length:** Limit the length of reply description(number of displaying words)
  - **Number of replies:** How many replies are shown per request.
  - **Limit the length of topic title:** determine the length of topic title
  - **Show date**                              
![](https://github.com/mostafa272/CurrentUserItemsforbbpress/blob/master/reply_widget.png)