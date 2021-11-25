# Welcome to the gl_kernel_procamp_2021 wiki!
## Commit naming convention
Please use the following rule to create commit message

\<TAG\>: \<Action\> \<Short description\> &emsp;&emsp;&emsp;\/\/ - commit title  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;\/\/ - empty line  
\<Detailed description\>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;\/\/ - detailed description of you changes   

\<TAG\> - usually this is task you performed    ("TASK01")  
\<Action\> - usually describe change in the commit ("Add", "Change", "Modify", "Remove", "Fix", etc)  
Please pay attention that Action is used in "imperative mood".  

\<Short description\> - What was done  
\<Detailed description\> - More details about change  

More info could be found here:  
https://www.kernel.org/doc/html/v4.12/process/submitting-patches.html?highlight=imperative%20mood#describe-your-changes

## How to fork your the repository
Press fork button on a main page of repository you want to fork

![fork](https://upload.wikimedia.org/wikipedia/commons/3/38/GitHub_Fork_Button.png)

## How to perform development
### Clone your forked repository
`$git clone git@github.com:yourname/gl_kernel_procamp_2021.git`
### Check remotes for your repository
`$cd gl_kernel_procamp_2021`  
`$git remote --v`  
`origin	git@github.com:yourname/gl_kernel_procamp_2021.git (fetch)`  
`origin	git@github.com:yourname/gl_kernel_procamp_2021.git (push)`  

