# Create your first Typescript Program

## Create Program Hello.ts
Let's see how you can make and run your first Typescript program using Notepad and command prompt:

1. Open command prompt 
1. Create a folder called `ram` in `c:` drive.  
1. Go to folder `c:\ram` using >`cd c:\ram`   command.
1. Create a file  `Hello.ts`  using any text editor like Notepad.
1. Extension of the file must be `.ts`   
1. Add following statement in the file   
   `document.write("Hello Typescript")` 
1. Save the file in `c: \ram` folder.

## Compile program 
1. Compile your program using following command 
`C:\ram>tsc hello.ts`
1. Above command will compile and create `hello.js`

## Run program 
1. You can run Hello.js file using following command 
`node Hello.js`
1. If you are able to see “Hello Typescript”  at the command prompt then congratulations, you have run your first Typescript program.

## Use Typescript in HTML 
1. You can include compiled Hello.js file in an HTML and use like simple javascript

`<html>`
`<head>`
    `<script src="Hello.js"></script>`
`</head>`
`</html>`
 
