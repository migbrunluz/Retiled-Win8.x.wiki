Welcome to the Retiled wiki!

this is made for reviving dead bing and msn apps so that you can see live tiles like its 2014 all over again,i loved windows 8.1 but i havent experienced live tiles and its uis in years,despite the fact i used 8.1 years ago when i was a kid so i havent experienced most of what the apps were

# (yes its a "partial" revival,that means most uis wont work)
 
  

### INSTALLATION
(v1) go to openweathermap
get your own api key
wait for a few hours according to the api docs from openweathermap
replace the openweather map api key placeholder with your own
same thing for finnhub
replace locationid and city name with the one you put on the accuweather app via http debugger
add these to your hosts file under ::1  localhost 

127.0.0.1 (lang)-(country).appex-rf.msn.com <-- your own language and country (example being pt-br for portuguese brazillian)
127.0.0.1          travel.tile.appex.bing.com
127.0.0.1         foodanddrinktile.appex.bing.com
127.0.0.1        service.weather.microsoft.com
127.0.0.1       cdf-anon.xboxlive.com
127.0.0.1      w8api.accuweather.com
127.0.0.1     finance.services.appex.bing.com

set these to your hosts file,save it somewhere and remove the .txt extension,move it back to the original folder replacing it
install python,set python to use PATH
ctrl l into retiled (extracted) and type pip install -r requirements.txt
run charles proxy to debug and see if the feeds errored out or the script did too
run retiled and restart explorer and voila you have working live tiles


## FOR RETUBED (MODDED MYTUBE,v1.0.0 WITH INVDIOUS/YOUTUBEI SOON)
127.0.0.1        www.yooutbe.com
127.0.0.1        www.goggleapis.com

 
## mytube will not pick up these redirects unless you redirect them yourselves via http debugger pro or using the session i saved for retubed,which again is an wip

# INNERTUBE MAY RATE LIMIT YOU IF YOU MAKE RETUBED SEND TOO MUCH REQUESTS,THIS WILL GIVE YOU THE "Sign in to confirm your not a bot" ERROR,i recommend waiting a few minutes or hours or use the invidious version

### INSTALLATION GUIDE: v2.0.9600/9200 (STILL IN THE WORKS)
run pip install -r requirements.txt on the directory where retiled v2 is
upon opening the script put your accuweather api key
then it detects your language and moves hosts to your drivers/etc folder in system32 (alternatively use the hosts method in v2,that saves alot of time)
since it uses query checks it will support using live tiles,pinned locations for both accuweather and msn weather
overview should be in the code but its experimental,hopefully it will make pinning apps work
accuweather should use your api key + alert/normal bg and use its own icons
msn should do the same,but it is scraping the msn website for forecast data,badge function/weather alert should be implemented + its icons

### welcome back to 2014 i guess





