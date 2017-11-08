For doc generation, we are using TypeDoc:
* http://typedoc.org/

The TypeDoc setup is all already configure in package.json. 
* https://github.com/phtj/gs-JSON/blob/master/package.json

To install the required dependencies on your local computer, clone this repository, start GitShell in the repository root folder, and type:
* npm install

After installing, to generate the documentation, start GitShell in the repository root folder and type:
* npm run build-docs

In future, we plan to use TypeDoc together with Jekyll. This way, we can create a github.io website that contains all the documentation.
* https://blog.ironcorelabs.com/create-beautiful-documentation-7c66a2c5fa19