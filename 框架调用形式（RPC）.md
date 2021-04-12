## WSDL文档元素：
文件是以XML格式定义的，内容分成了5大元素：
* 1、<types>：webservice使用的数据类型，它是独立以机器和语言的类型定义，这些数据类型被<message>标签所使用。
* 2、<message>：webservice使用的消息，它定义了webservice函数的参数。在webservice中输入参数和输出参数需要分开定义，使用不同的message标签体。message定义的输入输出参数，被<portType>标签使用。
* 3、<portType>：webservice执行操作。该标签引用<message>标签定义的函数来描述函数的签名(操作名、输入参数、输出参数)
* 4、<binding>：webservice通信协议。在portType中定义的每一项操作，都在此绑定中实现。
* 5、<service>：该标签定义每一绑定的端口地址。


一。such as :postman 调用webservice的形式

二、请求WebService时的Body结构

* `<?xml version="1.0" encoding="utf-8"?>`
* `<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">`
* 　　`<soap:Body>`
* 　　　　`<getWeather xmlns="http://WebXml.com.cn/">`
* 　　　　　　`<theCityCode>string</theCityCode>`
* 　　　　　　`<theUserID>string</theUserID>`
* 　　　　`</getWeather>`
* 　　`</soap:Body>`
* `</soap:Envelope>`



详细说明：

（1） getWeather是方法名。

（2）theCityCode、theUserID是方法参数。

三、WebService响应时的Body结构
* `<?xml version="1.0" encoding="utf-8"?>`
* `<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">`
* 　　`<soap:Body>`
* 　　　　`<getWeatherResponse xmlns="http://WebXml.com.cn/">`
* 　　　　　　`<getWeatherResult>`
* 　　　　　　　　`<string>string</string>`
* 　　　　　　　　`<string>string</string>`
* 　　　　　　`</getWeatherResult>`
* 　　　　`</getWeatherResponse>`
* 　　`</soap:Body>`
* `</soap:Envelope>`


详细说明：

（1）getWeatherResult是方法的返回值。

linq中多层次查询报错：
可以使用XX.AsEnumerable()来进行中转

***
