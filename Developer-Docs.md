### Filters
1. [yikes-mailchimp-form-title]()

___________________________________________________


###### 1) yikes-mailchimp-form-title

**Description**

This filter is executed when the specified MailChimp form is rendered on the front end of your site and can be used to alter the title of a given form.

**Usage**

Applies to a specific form

```php
function alter_mailchimp_form_title( $form_title ) {
	$form_title = 'New Form Title';
	return $form_title;
}
add_action( 'yikes-mailchimp-form-title-2' , 'alter_mailchimp_form_title' );
```

**Parameters**


**Examples**


**Placement**

**Source Code**