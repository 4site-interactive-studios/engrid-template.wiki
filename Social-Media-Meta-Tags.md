In Engaging Networks, you can insert the "Social Media" widget into a page. This will set page level meta tags, but in the event, an editor does not do this you still want fallback tags that get used by Facebook and Twitter. Below is the exact setup needed to allow for fallback tags with Social Media widget tags that can override them.


***

# Page Template Input
## PAGE TEMAPLTE - HEADER
`<title>${page~title} | - Organizational Name</title>`

`<!-- Social network account meta tags -->`

`<meta property="twitter:account_id" content="1234567" />`

`<!--<meta property="fb:app_id" content="FBAPPID">-->`

`<!-- Fallback Twitter Large Card meta tags -->`

`<meta name="twitter:card" content="summary_large_image">`

`<meta name="twitter:site" content="@twitterid">`

`<meta name="twitter:creator" content="@twitterid">`

`<meta name="twitter:title" content="${page~title}">`

`<!-- <meta name="twitter:description" content=""> -->`

`<meta name="twitter:image" content="https://example.org/default-social-share-1200x628.jpg">`

## PAGE TEMPLATE - FOOTER
`<!-- Fallback Facebook meta tags -->`

`<!-- General Social Sharing meta tags -->`

`<meta property="og:title" content="${page~title}" />`

`<meta property="og:site_name" content=" - Organizational Name" />`

`<meta property="og:image" content="https://example.org/default-social-share-1200x628.jpg" />`

***

# Actual Page Output
## BEGIN `<head>`

`<title>Fusce tempus, justo id maximus gravida | - Organizational Name</title> `

`<!-- Social network account meta tags --> `

`<meta property="twitter:account_id" content="1234567"> `

`<!--<meta property="fb:app_id" content="FBAPPID">--> `

`<!-- Fallback Twitter Large Card meta tags --> `

`<meta name="twitter:card" content="summary_large_image"> `

`<meta name="twitter:site" content="@twitterid"> `

`<meta name="twitter:creator" content="@twitterid"> `

`<meta name="twitter:title" content="Fusce tempus, justo id maximus gravida"> `

`<!-- <meta name="twitter:description" content=""> --> `

`<meta name="twitter:image" content="https://example.org/default-social-share-1200x628.jpg"> `

### BEGIN Inserted by Engaging Networks in page `<head>`
`<meta name="title" content="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur dictum sodales venenatis."> `

`<meta property="og:title" content="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur dictum sodales venenatis."> `

`<meta property="og:description" content="Maecenas at neque nec magna tincidunt egestas in quis erat. Pellentesque sagittis egestas velit, vitae vehicula arcu congue ultricies. Sed bibendum, leo nec luctus sollicitudin, quam libero faucibus justo, sit amet tristique risus lorem sollicitudin nisi. Aliquam laoreet erat quis elit imperdiet, non elementum elit pretium. Pellentesque aliquam, ex sit amet ullamcorper pellentesque, nibh neque tincidunt quam, sed pretium nisi augue nec justo. Vestibulum cursus neque eget facilisis ultricies. Nulla sem sapien, posuere vitae convallis non, accumsan at turpis."> `

`<meta name="description" content="Maecenas at neque nec magna tincidunt egestas in quis erat. Pellentesque sagittis egestas velit, vitae vehicula arcu congue ultricies. Sed bibendum, leo nec luctus sollicitudin, quam libero faucibus justo, sit amet tristique risus lorem sollicitudin nisi. Aliquam laoreet erat quis elit imperdiet, non elementum elit pretium. Pellentesque aliquam, ex sit amet ullamcorper pellentesque, nibh neque tincidunt quam, sed pretium nisi augue nec justo. Vestibulum cursus neque eget facilisis ultricies. Nulla sem sapien, posuere vitae convallis non, accumsan at turpis."> `

`<meta property="og:image" content="https://example.org/default-social-share-1200x628.jpg"> `

`<link rel="canonical" href="http://action.website.org/page/12345/action/1"> `

`<meta property="og:url" content="http://action.website.org/page/61182/action/1"> `

### END Inserted by Engaging Networks in page `<head>`
## END `<head>`

`<!-- Fallback Facebook meta tags -->`

`<!-- General Social Sharing meta tags --> `

`<meta property="og:title" content="Fusce tempus, justo id maximus gravida"> `

`<meta property="og:site_name" content="Organizational Name"> `

`<meta property="og:image" content="https://example.com/default-social-share-1200x628.jpg">  ` 