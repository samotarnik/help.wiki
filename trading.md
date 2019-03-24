# Trading Infrastructure Resources

## Unsorted Links

* [SEC order types](https://www.sec.gov/investor/alerts/trading101basics.pdf)
* [SEC Fast Answers](https://www.sec.gov/fast-answers)
* [Matching engine vendors](http://www.marketswiki.com/wiki/Trade_matching_engine)
* [Matching engine vendors 2](https://www.celent.com/digital_services/vendormatch/types/order-matching-engines)
* [GitHub topic](https://github.com/topics/matching-engine)
* [Java trading engine](https://web.archive.org/web/20170628020322/http://bearcave.com/software/market_trading)
* [Simulating an exchange in Scala](http://falconair.github.io/2015/01/05/financial-exchange.html)
* [Scala matching engine](https://eprystupa.wordpress.com/2012/12/23/prototyping-a-matching-engine-with-scala-and-cucumber/)
* [Practical .NET for Financial Markets](https://www.amazon.com/Practical-Financial-Markets-Experts-Voice/dp/1590595645/)


## Unsorted Videos

* [LMAX Disruptor and the Concepts of Mechanical Sympathy](https://www.youtube.com/watch?v=Qho1QNbXBso)
* [GOTO 2015 • Low Latency Java in the Real World: LMAX Exchange & the Zing JVM • Gil Tene](https://www.youtube.com/watch?v=6-oS2XHSGvk)
* [How to Build an Exchange (Jane Street)](https://www.youtube.com/watch?v=b1e4t2k2KJY)


## Market Order Matching Engines

https://github.com/IanLKaplan/matchingEngine/wiki/Market-Order-Matching-Engines

* failures in electronic trading have increased as the frequency and volume on the electronic networks has increased
* one of the first modern trading networks was Island, Josh Levine developed the matching enginge for the Island (ran on ms-dos)
* **dark pool networks** allow customers to trade with each other and do not publish trading information (except for trades that are eventually routed to the “public” networks)

#### terminology

* **bid** ... price in a buy order (offering 8999 USD for 1 BTC)
* **ask** ... price in a sell order (selling 1 BTC for 9001 USD)
* **spread** ... the gap between bid and ask price

#### order types

| type | desc |
|---|---|
| **market order** | an order to buy or sell at the best available price at the time the order is submitted. may be filled at multiple prices if the order is not filled in a single match. cannot be cancelled. "i want to buy 1 BTC at the market price. |
| **limit order** | |
| **stop order** | |


## Yet More Stuff

* [Other Jane Street videos](https://www.youtube.com/channel/UCDsVC_ewpcEW_AQcO-H-RDQ/videos)
* [Demise of the low-level programmer](https://www.gamasutra.com/view/news/126423/Opinion_The_Demise_Of_The_Low_Level_Programmer.php)
* [AltDevBlogADay videos](https://www.youtube.com/user/LoadHitStore/videos)
* https://groups.google.com/forum/#!topic/mechanical-sympathy/B1hswsTKHHE
* [TPJ](https://vimeo.com/channels/fmftpj)
* https://www.google.com/search?q=order+matching+engine
