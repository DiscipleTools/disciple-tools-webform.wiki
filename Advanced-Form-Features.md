# Campaigns tags

Add &campaigns=awesome_tag to the form url or campaigns="awesome_tag" to the shortcode to automatically pass a campaigns tag to the contact record when someone fills out the form.
![image](https://user-images.githubusercontent.com/24901539/167617372-142ee85c-28e7-4278-9923-40d97e2381ff.png)

## Webform link
```
https://example.com/wp-content/plugins/disciple-tools-webform/public/form.php?token=82f8199c3406bd13b43e707e60287b5c&campaigns=awesome_tag
```

## in iframe link
```
<iframe src="https://example.com/wp-content/plugins/disciple-tools-webform/public/form.php?token=82f8199c3406bd13b43e707e60287b5c&campaigns=awesome_tag" style="width:100%;height:550px;" frameborder="0"></iframe>
```

## In a shortcode
```
[dt-webform id="30" button_only="false" campaigns="awesome_tag"]
```

## In the url of a page with a shortcode

Page url example: 
```
https://example.com/landing-page/?campaigns=awesome_tag
```
with shortcade. The campaigns value "xyz" in the shortcode is treated as a default and will be overwriten.
```
[dt-webform id="30" campaigns="xyz"]
```
