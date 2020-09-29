1. Content-Disposition:What are the differences between “inline” and “attachment”?
*  With inline, the browser will try to open the file within the browser.
*  attachment will force it to download.
https://stackoverflow.com/a/1395173

2. How to get file name from content-disposition (attached)
https://stackoverflow.com/a/40940790

3. AspNetCore can be used for both “inline” and “attachment”
return File(fileStream, contentType, fileName);
no need to add this.Response.Headers.Add("Access-Control-Expose-Headers", "Content-Disposition");

4. Filename can be formed server side.