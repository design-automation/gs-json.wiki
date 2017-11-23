The docs can be seen here:
* https://phtj.github.io/gs-json

For doc generation, we are using TypeDoc:
* http://typedoc.org/

The TypeDoc setup is all already configure in package.json. 
* https://github.com/phtj/gs-JSON/blob/master/package.json

To install the TypeDoc dependencies on your local computer, clone this repository, start GitShell in the repository root folder, and type:
* npm install

After installing, to generate the documentation, start GitShell in the repository root folder and type:
* npm run docs

To document your code, you just add comments to your code, following the TypeDoc guide:
* http://typedoc.org/guides/doccomments/

For example:
>     /**
>      * Comment for method ´doSomething´.
>      * @param target  Comment for parameter ´target´.
>      * @returns       Comment for return value.
>      */
>     function doSomething(target:any, arg:any):number {
>         return 0;
>     }

In future, we plan to use TypeDoc together with Jekyll. This way, we can create a github.io website that contains all the documentation.
* https://blog.ironcorelabs.com/create-beautiful-documentation-7c66a2c5fa19