重新加载项目时VS报错：    
**项目受源代码管理。向源代码管理注册此项目时出错。建议不要对此项目进行任何更改**
***
![](https://cloud.githubusercontent.com/assets/19727083/17388620/e0034ca4-5a2f-11e6-80bb-82512fe82446.jpg)    
出现此问题的原因是由于project.csproj与sln.sln文件同时向svn注册了版本管理的信息，解决方法很简单

* 先移除sln文件中SVN注册信息    
打开 .sln文件 删除下面的内容并保存    
```
GlobalSection(SubversionScc) = preSolution
Svn-Managed = True
Manager = AnkhSVN - Subversion Support for Visual Studio
EndGlobalSection
```    
* 删除csproj文件中SVN注册信息    
打开出错项目的 .csproj文件 删除下面的内容并保存  
```
<SccProjectName>Svn</SccProjectName>
<SccLocalPath>Svn</SccLocalPath>
<SccAuxPath>Svn</SccAuxPath>
<SccProvider>SubversionScc</SccProvider> 
```      
* 恢复.sln文件    
将.sln中删除的内容恢复，保存后问题解决~    
```
GlobalSection(SubversionScc) = preSolution
Svn-Managed = True
Manager = AnkhSVN - Subversion Support for Visual Studio
EndGlobalSection
```    