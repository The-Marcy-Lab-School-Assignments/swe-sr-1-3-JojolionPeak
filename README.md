# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf).

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

 ### Explanation



The `findIndex` **higher order array method** finds and returns the ***index*** of the first element that satisfies a *condition* in a given array, or if no elements satisfy the condition, -1 is returned instead.

>MDN Documentation [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)


Similarly, the `indexOf` ***array method*** checks an array for an element and retuns its ***index*** if it's found within the array, and -1 if it's not in the array.

>MDN Documentations [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)

However, the `IndexOf` method takes in the *search element* as a paramater  and checks the array for the index of the ***inputted element***, whereas, the `findIndex` method, checks to see whther or not the elements of an array pass a *specified condition*, and returns the index of the first element that ***passes that condition***.

 ### Example indexOf

```js
const array = ['a', 'b', 'c']
const findLetter = (letter) => {
    return array.indexOf(letter) //returns the index of the inputted letter
}
```

 ### Example findIndex

```js
const array = [10, 20, 30, 40, 50, 60]
const firstAbove30 = (array) => {
    return array.findIndex((el) => el > 30)  //returns the index of the first elemenet that has a avlue over 30
}
```
