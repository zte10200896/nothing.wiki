Add external dependency
<br/>
//添加外部依赖关系
<br/>
Marc-André Barbeau edited this page on 29 Nov 2016 · 30 revisions
<br/>
//
<br/>
Quick example:
<br/>
//快速示例：
<br/>
In this example we'll show how you can add angular2-jwt to the angular2-seed.
<br/>
//在这个例子中，我们将展示如何在angular2-seed中添加angular2-jwt。
<br/>
1) Install the npm dependency.
<br/>
//安装npm依赖关系
<br/>
          npm install angular2-jwt --save
<br/>
2) Reference the dependency inside of any TypeScript file part of the project.
<br/>
在项目的某个部分的所拥有的TypeScript 文件内引用所要使用的外部依赖（比如：angular2-jwt/angular2-jwt）
<br/>
Inside src/client/app/+about/components/about.component.ts use:
<br/>
//在src/client/app/+about/components/about.component.ts这个文件内部引用了angular2-jwt/angular2-jwt 
<br/>
` import * as jwt from 'angular2-jwt/angular2-jwt';
  // ...
  console.log(jwt.AuthConfig);`
<br/>
3) Potentially restart the server: control+c > npm start, as hot module reloading may fail.
<br/>
//可能需要重新启动服务器：control + c> npm start，因为热模块重新加载可能失败。
<br/>
<p>
Could not find input file /Users/mharwood/projects/labs/angular-seed/angular2-seed/src/client/src/client/hot_loader_main.ts. This is probably an issue of gulp-typescript.
Please report it at https://github.com/ivogabe/gulp-typescript/issues
</p>