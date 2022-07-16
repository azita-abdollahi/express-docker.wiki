HTTP Headers 

X-Content-Type-Options:

​	The **[`X-Content-Type-Options`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)** response HTTP header is a marker used by the server to indicate that the [`MIME types`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types) 	advertised in the [`Content-Type`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) headers should be followed and not be changed. The header allows you to avoid       	[MIME type sniffing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types#mime_sniffing) by saying that the MIME types are deliberately configured.

X-XSS-Protection:

​	HTTP headers are used to pass additional information with HTTP response or HTTP requests.The [`X-XSS-Protection`](https://www.geeksforgeeks.org/http-headers-x-xss-protection/) 	in HTTP header is a feature that stops a page from loading when it detects XSS attacks. This feature is becoming 	    	unnecessary with increasing content-security-policy of sites.

X-Robots-Tag:

​	There are a few types of directives that tell search engine bots what pages and other content search engine bots will 	be allowed to [crawl and index](https://www.searchenginejournal.com/search-engines/crawling-indexing/). The most commonly referred to are the robots.txt file and the meta robots tag.The 		   	[robots.txt](https://www.searchenginejournal.com/technical-seo/meta-robots-tags-robots-txt/) file tells search engines to crawl a specific part of your website, whether it be a page, a subfolder, etc.

​	The [`X-Robots-Tag`](https://www.searchenginejournal.com/everything-you-need-to-know-about-the-x-robots-tag/314561/#close) differs from the robots.txt file and meta robots tag, though, in that the X-Robots-Tag is a part of the 	HTTP header that controls indexing of a page on the whole, in addition to specific elements on a page.

X-Download-Options:

​	The [`X-Download-Options`](https://docs.microsoft.com/previous-versions/windows/internet-explorer/ie-developer/compatibility/jj542450(v=vs.85)?#the-noopen-directive) HTTP header indicates that the browser (Internet Explorer) should not display the option to 	"Open" a file that has been downloaded from an application, to prevent phishing attacks as the file otherwise would 	   	gain access to execute in the context of the application.

X-Permitted-Cross-Domain-Policies:

​	You can implement [`X-Permitted-Cross-Domain-Policies`](https://sersart.com/x-permitted-cross-domain-policies/) header to instruct the browser on how to handle the    	     	requests over a cross-domain. By implementing this header, you restrict loading your site’s assets from other domains     	to avoid resource abuse.

Referrer-Policy:

​	The **[`Referrer-Policy`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy)** [HTTP header](https://developer.mozilla.org/en-US/docs/Glossary/HTTP_header) controls how much [referrer information](https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns) (sent with the [`Referer`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) header) should 	be included with requests. Aside from the HTTP header, you can [set this policy in HTML](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy#integration_with_html).

X-Frame-Options:

​	The **[`X-Frame-Options`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)** [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) response header can be used to indicate whether or not a browser should be allowed to        	render a page in a [`frame`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame), [`iframe`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), [`embed`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed) or [`object`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object). Sites can use this to avoid [click-jacking](https://developer.mozilla.org/en-US/docs/Web/Security/Types_of_attacks#click-jacking) attacks, by ensuring 	that their content is not embedded into other sites.

example in Nginx:

```
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header X-Robots-Tag none;
add_header X-Download-Options noopen;
add_header X-Permitted-Cross-Domain-Policies none;
add_header Referrer-Policy no-referrer;
proxy_hide_header X-Frame-Options;
```

Other References:

[HTTP headers - HTTP | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)

[HTTP headers | X-XSS-Protection - GeeksforGeeks](https://www.geeksforgeeks.org/http-headers-x-xss-protection/)

[What is the http-header "X-XSS-Protection"? - Stack Overflow](https://stackoverflow.com/questions/9090577/what-is-the-http-header-x-xss-protection/57802070#57802070)

[What is cross-site scripting (XSS) and how to prevent it? | Web Security Academy (portswigger.net)](https://portswigger.net/web-security/cross-site-scripting)

[X-Content-Type-Options - HTTP | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)

[Secure Apache & Nginx MIME types with X-Content-Type-Options nosniff (geekflare.com)](https://geekflare.com/secure-mime-types-in-apache-nginx-with-x-content-type-options/)

[MIME types (IANA media types) - HTTP | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

[Content-Security-Policy Header ⟶ CSP Reference & Examples](https://content-security-policy.com/)

[iframe - X-Frame-Options in nginx to allow all domains - Stack Overflow](https://stackoverflow.com/questions/47405597/x-frame-options-in-nginx-to-allow-all-domains)

[Referer header: privacy and security concerns - Web security | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns)

[http - What does `X-Download-Options: noopen` does? - Stack Overflow](https://stackoverflow.com/questions/71516469/what-does-x-download-options-noopen-does)





