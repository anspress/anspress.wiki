# Installation

First download AnsPress from:
***

 [recommended]WordPress admin dashboard > Go to Plugins > Add New > And search for:
 >AnsPress - Question and answer plugin

 [only for developers] directly from [GitHub](https://github.com/open-wp/anspress)
##### After that follow AnsPress built-in installer.

[recommended]For AnsPress basepage use full-width theme template.

Page Shortcode
>[anspress]

Add anspress shortcode to your base page for anspress to work properly.

###### Can I override theme ?
Yes, you can override the theme file easily. Simply follow below steps:
* Create a anspress dir inside your currently active wordpress theme directory.
* Copy file which you want to override from AnsPress theme dir to currently created dir in your WordPress theme folder.

######[Social login](https://wordpress.org/plugins/wordpress-social-login/)
For activating social login install WordPress Social Login(wordpress plugin) and activate it. 
Then add API keys of providers. And thats all, rest of things will be handled by AnsPress.
######[Syntax highlighter](https://wordpress.org/plugins/crayon-syntax-highlighter/)
For activating syntax highlighter install Crayon Syntax Highlighter(wordpress plugin) and activate it.

######I have double titles what do I do?

Go to your AnsPress options panel and check the checkbox in General tab.
######My SEO <title></tile> are empty what should I do?

That's because  you renamed the AnsPress base page title.Go to your basepage and for the title use [anspress].If you want to rename the title go to AnsPress > Options > Pages.
######I get 404 when I click on the question title.
(Posibile fix)Go to Anspress > option > permalink > type question in the text box and save.In SEO by Yoast uncheck force rewrite rule.
######My emails are Weird emails what should I do?
Go to Anspress > option > general and scroll down to "Weird emails"