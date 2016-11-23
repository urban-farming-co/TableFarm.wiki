# The website is down
* Given you are logged into the bluemix console:
* Scroll down to the "containers" section and if the "status" says "stopped" then click on it. Once the page has loaded, click on the top container within the "containers in this group" section. At the top right, you should see a "restart" button.

# The raspberry pi isn't updating the website.
* It's lost internet connection.
 *  Plug it into a TV using HDMI, and attempt to open the internet browser - probably you'll have to re-enter the password. This may cause it to upload a picture of something other than the plant to the website:
    *   Go to console.eu-gb.bluemix.com and navigate to the elephant sql service, go to their dashboard. Click on the "browser" tab and then on "tables", click on "livedata" in the drop down and "execute". This will give you the ID of the image you need to remove, call it X. In the input box put "UPDATE TABLE "ubanfarming.livedateyo" SET image=NULL WHERE id = <X>"  - Should make an interface for this.


# Mailing list emails aren't going out.
* They have great customer service!


If all else fails:

Call me. I'll keep my contact details up to date on my website cv - karenmcculloch.xyz/cv