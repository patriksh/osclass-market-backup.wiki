### Init related<br>
_init_ inits on the front end useful for enqueueing scripts and styles<br>
_init_admin_ inits on the admin end useful for enqueueing scripts and styles<br>
<br>
### Ajax related<br>
_ajax_my_hook_ Run when AJAX request sent from frontend.<br>
_ajax_admin_my_hook_ Run when AJAX request sent from admin.<br>
<br>
### Item/Ad related<br>
_pre_item_post_ Run before an item is posted.<br>
_show_item_ Run at the beginning of item's detail page. $item is passed as argument. NOTE: This will be execute BEFORE the header<br>
_item_detail_ Run at the middle of item's detail page. $item is passed as argument. USE THIS is you want to make an attributes plugins<br>
_activate_item_ Run when an item is activated. $id is passed as argument<br>
_deactivate_item_ Run when an item is deactivated. $id is passed as argument<br>
_enable_item_ Run when an item is enable. $id is passed as argument<br>
_disable_item_ Run when an item is disable. $id is passed as argument<br>
_posted_item_ Run when an item is posted. $item is passed as argument<br>
_edited_item_ Run when an item is edited. $item is passed as argument<br>
_new_item_ Run at the form for publishing new items<br>
_add_comment_ When some user add a comment to an item. $item is passed as argument<br>
_location_ Run at item's detail page. Just after item_detail hook<br>
_item_form_ Run at publish new item form. USE this if you want to make an attributes plugin. $catId is passed as argument<br>
_post_item_ Run before a publish new item page is loaded<br>
_before_item_edit_ Run before a edit item page is loaded<br>
_item_edit_ Run at editing item form. Same as item_form/item_detail. $item is passed as argument<br>
~~_item_edit_post_ Run after submitting the information when editing an item~~ **DEPRECATED** removed in v3.2 use edited_item instead<br>
~~_item_form_post_ Run after submitting the information when publishing an item. $catId, and $id are passed as argument~~ **DEPRECATED** removed in v3.2 use posted_item instead<br>
~~_after_item_post_ Run after 'item_form_post' and some other actions (send emails,...) ~~ **DEPRECATED** removed in v3.2 use posted_item instead<br>
<br><br>
_delete_item_ When an item is deleted. $id is passed as argument<br>
_item_premium_on_ When an item is marked as premium<br>
_item_premium_off_ When an item is unmarked as premium<br>
_item_spam_on_ When an item is marked as spam (since 2.4)<br>
_item_spam_off_ When an item is unmarked as spam (since 2.4)<br>
_item_contact_form_  Run at the contact item publisher form, so you could add your own filters and options (since 3.1)<br>
_hook_email_item_inquiry_ Run when an inquiry email is sent. $item is passed as argument.<br>
_hook_email_item_validation_ Run when an inquiry email is validated. $item is passed as argument.<br>
_hook_email_item_validation_non_register_user_ $item is passed as an argument.<br>
_hook_email_new_item_non_register_user_ $item is passed as an argument.<br>
<br>
### Resource related<br>
_regenerate_image_ Run before an image is regenerated. $resource is passed as an argument.<br>
_delete_resource_ Run after a resource is deleted. $resource is passed as an argument.<br>
_uploaded_file_ Run after a file is uploaded. $resource is passed as an argument.<br>
<br>
### Comment related<br>
_edit_comment_ $id is passed as argument<br>
_enable_comment_ $id is passed as argument<br>
_disable_comment_ $id is passed as argument<br>
_activate_comment_ $id is passed as argument<br>
_deactivate_comment_ $id is passed as argument<br>
_delete_comment_ $id is passed as argument<br>
_add_comment_ $id is passed as argument<br>
_hook_email_new_comment_user_ Run when email sent to user after a new comment is posted. $item is passed as argument.<br>
_hook_email_new_comment_admin</b> &nbsp;: Run when email sent to after a new comment is posted. $item is passed as argument.<br>
_hook_email_comment_validated_ $comment is passed as argument.<br>
<br>
### User related<br>
_before_user_register_ Run before the user registration form is processed.<br>
_register_user_ Run when an user complete the registration process. $user is passed as argument<br>
_validate_user_ Run when an user gets validated (if they didn't do it automatically)<br>
_logout_user_ Run when an user logout on your site. $userId is passed as argument<br>
_user_register_form_ Run after the form for users registration. Useful if you want to add special requirements to your users<br>
_user_register_completed_ Run after registration of an user is completed.<br>
_user_form_ Run after the form of user's profile<br>
_delete_user_ When an user is deleted. $id is passed as argument<br>
_register_email_taken_ Run when email used at register is already exist (*3.1*)<br>
_pre_user_post_ Run before an user complete the registration, or edit his account (*3.1*)<br>
_user_register_completed_ $userId is passed as an argument.<br>
_user_edit_completed_ $userId is passed as an argument.<br>
_hook_email_admin_new_user_ Run when admin emailed after user account activated.<br>
_hook_email_user_registration_ Run when a user registration email is created, just before the "validate_user" hook.<br>
_hook_email_user_validation_ Run when a non-admin user is validated, or when activation is resent. $user, $input are sent as arguments.<br>
_hook_email_send_friend_ Run when a friend email is sent. $item is passed as argument.<br>
_hook_email_user_forgot_password_ Run when user requests new password. $user, $password_url are sent as arguments.<br>
_hook_email_contact_user_ Run when contact email sent to user. $id, $yourEmail, $yourName, $phoneNumber, $message are sent as arguments.<br>
<br>
### Search related<br>
_before_search_ Run before a search request.<br>
_search_ Run at search page. Object $search is passed as argument<br>
_search_form_ Run at the search's form, so you could add your own filters and options. $catId is passed as argument<br>
_search_conditions_ Run when the search is submitted, useful to add new conditions to search<br>
_custom_query_ Run when a custom query is processed. $key and $value are passed as arguments.<br>
<br>
### Feed related<br>
_feed_ Run at feed page. $feed is passed as argument<br>
_feed_XYZ_ Run at XYZ's feed page (see extra feeds plugin). $items is passed as argument<br>
<br><br>
<br>
### HTML related<br>
_before_error_page_ Run before generating an error page<br>
_after_error_page_ Run after generating an error page<br>
_header_ Run at header<br>
_footer_ Run at footer<br>
_admin_menu_ Run in the middle of the admin's menu. Useful to add your custom options to Osclass/Plugins<br>
_admin_header_ Run at the header in the admin panel<br>
_admin_footer_ Run at the footer in the admin panel<br>
_user_menu_ Run in the middle of the user's account menu. Useful to add custom options to user's account menu<br>
_before_html_ Before the html is displayed on the browser<br>
_after_html_ After the html is 'displayed'. Note: This run is on the server, it's run after the HTML code is sent to the browser, since some resources are loaded externally (JS, CSS, images,...) it's run before the HTML complete its load process.<br>
<br><br>
<br>
### Cron<br>
_cron_ Run at manual cron system<br>
_cron_hourly_ Run at manual cron system hourly<br>
_cron_daily_ Run at manual cron system daily<br>
_cron_weekly_ Run at manual cron system weekly<br>
<br><br>
<br>
### Sitemap related<br>
_before_sitemap_ Run before generating the sitemap<br>
_after_sitemap_ Run after generating the sitemap<br>
<br><br>
<br>
### Others<br>
_delete_locale_ When a locale is deleted. $locale is passed as argument<br>
_delete_category_ Run at category deletion<br>
<br><br>
_before_rewrite_rules_ Run before the rewrite rules are generated, a pointer to the rewrite object is passed<br>
<br><br>
_after_rewrite_rules_ Run after the rewrite rules are generated, a pointer to the rewrite object is passed<br>
_admin_register_form_ Run after the form for contact site administrator. Useful if you want to add special requirements to your contacts.<br>
_contact_form_  Run at the contact admin form, so you could add your own filters and options (contact.php) (since 3.1)<br>
_init_ Run after frontend has finished loading.<br>
_init_admin_ Run after admin has finished loading.<br>
_theme_activate_ Run when a theme is activated. $theme is passed as an argument.<br>
_before_show_pagination_admin_ Run before pagination on admin pages.<br>
_after_show_pagination_admin_ Run after pagination on admin pages.<br>
_hook_email_alert_validation_ Run when alert email validated. $alert, $email, $secret are<br>
passed as arguments.<br>
_hook_email_new_email_ Run when user email is changed. $new_email, $validation_url are passed as arguments.<br>
_hook_alert_email_instant_ Run when an instant alert is sent. $user, $ads, $s_search are passed as arguments.<br>
_hook_alert_email_hourly_ Run when an hourly alert is sent. $user, $ads, $s_search are passed as arguments.<br>
_hook_alert_email_daily_ Run when a daily alert is sent. $user, $ads, $s_search are passed as arguments.<br>
_hook_alert_email_weekly_ Run when a weekly alert is sent. $user, $ads, $s_search are passed as arguments.<br>
<br>
### Admin toolbar<br>
_add_admin_toolbar_menus_ Run at the end of AdminToolbar::add_menus(), you can add more actions to toolbar before render it.<br>
<br>
