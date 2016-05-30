#Geb测试分享
###**WebDriver 是… …？**
   WebDriver是一个用来写网页自动化测试的工具。它致力于模拟真实用户的行为并尽可能的实现HTML上的交互。Selenium 2，又名 WebDriver，它的主要新功能是集成了 Selenium 1.0 以及 WebDriver，也就是说 Selenium 2 是 Selenium 和 WebDriver 两个项目的合并，即 Selenium 2 兼容 Selenium，它既支持 Selenium API 也支持 WebDriver API。
### **WebDriver原理**
webdriver是按照server – client的经典设计模式设计的。
server端就是remote server，可以是任意的浏览器。当我们的脚本启动浏览器后，该浏览器就是remote server，它的职责就是等待client发送请求并做出相应；

client端简单说来就是我们的测试代码，我们测试代码中的一些行为，比如打开浏览器，转跳到特定的url等操作是以http请求的方式发送给被 测试浏览器，也就是remote server；remote server接受请求，并执行相应操作，并在response中返回执行状态、返回值等信息；

  ![图片标题](https://leanote.com/api/file/getImage?fileId=574bc532ab644141b10216d6)
###**Geb测试代码**

> class LoginPage extends Page {
> 
>     static  url="auth/login"
>     static at={
>         waitFor{title=="用户登录"}
>     }
>     
>     static content = {
        loginName(required:false){$("#username",0)}
        loginPwd(required:false){$("#password")}
        loginButton(required:false){$("#loginBtn")}
> 
>     }
>     
>     def login(String phoneNum ,String pwd){
>         loginName.value(phoneNum)
>         loginPwd.value(pwd)
>         loginButton.click()
>   
>       }
>     }
> 
> 
> 
> ----------
> 
> 
>     
>      def "用户可以正常登录"(){
>         when:
>         to LoginPage
>         loginName.click()
>         loginName='13399288642'
>         loginPwd='admin1'
>         loginButton.click()
>         Thread.sleep(3000)
>         then :
>         at LandingPage
>     }

----------

###Geb测试异常及解决思路



>  geb.error.SingleElementNavigatorOnlyMethodException: Method click()
> can only be called on single element navigators but it was called on a
> navigator with size 2. Please use the spread operator to call this
> method on all elements of this navigator or change the selector used
> to create this navigator to only match a single element.

 
 **The solution**

 1.page页面获取的元素不唯一，geb获取到多个元素会报此错，重新获取元素，保证元素唯一
 2.具体的指明要获取多个元素中的第几个元素如： \$("div", 0)或者\$("div", 0, title: "section")

----------




>  org.openqa.selenium.InvalidElementStateException:   
> {"errorMessage":"Element is not currently interactable and may not be 
> manipulated","request":{"headers":{"Accept-Encoding":"gzip,deflate","Connection":"Keep-Alive","Content-Length":"27","Content-Type":"application/json;
> charset=utf-8","Host":"localhost:20656","User-Agent":"Apache-HttpClient/4.4.1    (Java/1.8.0_60)"},"httpVersion":"1.1","method":"POST","post":"{\"id\":\":wdc:1464585689847\"}","url":"/clear","urlParsed":{"anchor":"","query":"","file":"clear","directory":"/","path":"/clear","relative":"/clear","port":"","host":"","password":"","user":"","userInfo":"","authority":"","protocol":"","source":"/clear","queryKey":{},"chunks":["clear"]},"urlOriginal":"/session/f3c3f510-2625-11e6-bd5a-cf69d84f8a16/element/:wdc:1464585689847/clear"}}

 **The solution**

 1.跟浏览器窗口大小有很大的关系，一般要在配置文件中设置浏览器大小，防    止页面css样式变化而导致页面不可操作             phantomJsDriver.manage().window().maximize()



> Element is not currently visible and may not be manipulated exception  #11637
>

  **The solution**

 1.元素不可见时不可以操作，可能的原因是元素本身是不可见的，还有就是页面js或者ajax延迟加载隐藏元素还没有加载出来，要在触发js或者ajax后让浏览器等待服务器响应一定的时间后再进行操作
2.如果截图上已经可见隐藏元素显示出来，还报出些错，这个跟浏览器窗口大小有关系，一般配置好了，这个问题就可能避免
3.页面的js或者ajax没有被触发，原因也很多比如浏览器的js不兼容，触发不了，这时要修改js,还有定位的元素不够精准，范围太大

    

----------


 

> java.lang.AssertionError: no browser confirm() was raised  

**The solution**

 1.这个是在弹出confrim 或者alert时容易报的错，主要原因还是元素定位不准确，比如现在用的phantomJS对元素的定位就要精准，尽量定位到时a标签或者button上click()，定位元素范围要小

----------


  

> geb.waiting.WaitTimeoutException: condition did not pass in 60.0   
> seconds. Failed with exception: - See more at:

The solution

1.等待超时，可以延长一下等待时间，同时当前的运行环境，服务器的响应速度对Geb测试也有很大的影响，程序执行的快，而响应的时间长就会超时，所有只能估计一个大概等待时间
2.自己本身的错误，错误的页面跳转

----------


 

> [INFO  - 2016-05-26T09:46:48.760Z] SessionManagerReqHand -   
> _cleanupWindowlessSessions - Asynchronous Sessions clean-up phase starting NOW

**The solution**

1.在不断开romteServer的情况下再打开一个新的driver创建新的session继续执行测试
def setupSpec(){
        def phantomJsDriver= new PhantomJSDriver()
        phantomJsDriver.manage().window().maximize()
        this.driver=phantomJsDriver
        new WebDriverWait(driver,30000)
    }


