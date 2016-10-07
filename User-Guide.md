Welcome to the InteropAccessibilityTesting wiki!

This tool uses Axe-core on GitHub to complete accessibility test for Office Open Specification on MSDN web pages.
Environment Pre-requisites:

OS: Windows 10

Browser: Chrome

JavaScript runtime Node.js

Grunt:

After installing Node.js, open Node.js command prompt and input:

npm install -g grunt-cli

Steps:

Step 1. Get URLs to test. Two approaches:

a) From entry webpage. If your targeting test webpages are open specification webpages on MSDN, you can use this:

Input the entry URL (a protocol entry, like [MS-PPT], or entry of all protocols for a specific Microsoft product, like Exchange Server Protocol Documents), then click Get TOC item list

 ![Get toc item](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/GetToc.png)

Expandable TOC nodes will be clicked and all the TOC items will be obtained:

![TOC url](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/GenerateUrl.png)
 
The result is as follows. Set a specific path, then click Generate URL list, the URLs can be saved in a.txt file:
 
![Generate Url](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/RunResult.png)

b) From URL list. For webpages other than open specification, you can use this: Click Import URL list, then select the expected list file(.txt). In the .txt file, you can list your urls which are to be tested. 

![select file](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/select.png)
 
URLs in the list will be imported:

![Import Url](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/ImportUrl.png)
 
Step 2. Set test rules(Optional):

By default, link-name, image-alt and color-contrast rules are chosen to test. If additional tests are needed, click Configure test rules, all testable rules will be shown. Check/uncheck them to adjust the testing scope.

![Configure rules](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/SetRules.png)
 
Step 3. Test selected web pages:

Click “Start to test”, all selected URLs will be tested:
 
![Start testing](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/Test.png)
 
![Test finish](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/TestFinish.png)

Test result is as the following:
 
![Test result](https://github.com/JinghuiZhang-MSFT/InteropAccessibilityTesting/blob/master/WikiImage/TestResult.png)

