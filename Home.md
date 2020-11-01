            <?php 
               $adres = "https://www.currexy.com/exchange-rates";
               $ch = curl_init();
               $hc = "YahooSeeker-Testing/v3.9 (compatible; Mozilla 4.0; MSIE 5.5; Yahoo! Search - Web Search)";
               curl_setopt($ch, CURLOPT_REFERER, $adres);
               curl_setopt($ch, CURLOPT_URL, $adres);
               curl_setopt($ch, CURLOPT_USERAGENT, $hc);
               curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
               $site = curl_exec($ch);
               curl_close($ch);
               preg_match('@<div class="t fr bl tc b s16 ups18 bgd curr"><span class="in"><a href="https://www.currexy.com/exchange-rates/usd/azn">(.*?)</a></span></div>@si', $site, $azn);
               preg_match('@<div class="t fr bl tc b s16 ups18 bgd curr"><span class="in"><a href="https://www.currexy.com/exchange-rates/usd/try">(.*?)</a></span></div>@si', $site, $tl);			 
               preg_match('@<div class="t fr bl tc b s16 ups18 bgd curr"><span class="in"><a href="https://www.currexy.com/exchange-rates/usd/rub">(.*?)</a></span></div>@si', $site, $rubl);		
               preg_match('@<div class="t fr bl tc b s16 ups18 bgd curr"><span class="in"><a href="https://www.currexy.com/exchange-rates/usd/eur">(.*?)</a></span></div>@si', $site, $euro);	
               $azn = $azn[1];
               $tl = $tl[1];
               $rubl = $rubl[1];
               $euro = $euro[1];

?>