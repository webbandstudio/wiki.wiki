# JavaScript: What the heck is a Callback? / Что такое callback-функция в JavaScript?
_[Topic](https://codeburst.io/javascript-what-the-heck-is-a-callback-aba4da2deced) of [Brandon Morelli](https://codeburst.io/@bmorelli25) from [Codeburst.io](https://codeburst.io/)_

Learn and understand the basics of callbacks in just 6 minutes with easy examples.

## Preface
> Hey! I’m Brandon. I created [Codeburst.io](https://codeburst.io/) and I write JavaScript tutorials and articles to help beginners better understand the inner workings of Web Development. If you have any questions about the article, leave a comment and I’ll get back to you, or find me on twitter [@brandonmorelli](http://twitter.com/brandonmorelli). Lastly, when you’re ready to really dive into Web Development, Check out the [Best Courses for Learning Full Stack Web Development](https://codeburst.io/best-udemy-courses-for-learning-full-stack-web-development-45e2bd3ec28b)

## What is a Callback?
**Simply put:** _A callback is a function that is to be executed **after** another function has finished executing — hence the name ‘call back’._

**More complexly put:** _In JavaScript, functions are objects. Because of this, functions can take functions as arguments, and can be returned by other functions. Functions that do this are called **higher-order functions**. Any function that is passed as an argument is called a **callback function**._

^ That’s a lot of words. Lets look at some examples to break this down a little more.

## Why do we need Callbacks?
For one very important reason — JavaScript is an event driven language. This means that instead of waiting for a response before moving on, JavaScript will keep executing while listening for other events. Lets look at a basic example:

```javascript
function first(){
  console.log(1);
}

function second(){
  console.log(2);
}

first();
second();
```

As you would expect, the function `first` is executed first, and the function `second` is executed second — logging the following to the console:

```Javascript
// 1
// 2
```
All good so far.
But what if function `first` contains some sort of code that can’t be executed immediately? For example, an API request where we have to send the request then wait for a response? To simulate this action, were going to use `setTimeout` which is a JavaScript function that calls a function after a set amount of time. We’ll delay our function for 500 milliseconds to simulate an API request. Our new code will look like this:

```Javascript
function first(){
  // Simulate a code delay
  setTimeout( function(){
    console.log(1);
  }, 500 );
}
function second(){
  console.log(2);
}
first();
second();
```

It’s not important that you understand how `setTimeout()` works right now. All that matters is that you see we’ve moved our `console.log(1);` inside of our 500 millisecond delay. So what happens now when we invoke our functions?


```Javascript
first();
second();
// 2
// 1
```

Even though we invoked the `first()` function first, we logged out the result of that function after the `second()` function.

It’s not that JavaScript didn’t execute our functions in the order we wanted it to, it’s instead that **JavaScript didn’t wait for a response from `first()` before moving on to execute `second()`**.

So why show you this? Because you can’t just call one function after another and hope they execute in the right order. Callbacks are a way to make sure certain code doesn’t execute until other code has already finished execution.

## Create a Callback
Alright, enough talk, lets create a callback!

First, open up your Chrome Developer Console (_Windows: Ctrl + Shift + J_)(_Mac: Cmd + Option + J_) and type the following function declaration into your console:

```Javascript
function doHomework(subject) {
  alert(`Starting my ${subject} homework.`);
}
```

Above, we’ve created the function `doHomework`. Our function takes one variable, the subject that we are working on. Call your function by typing the following into your console:

```Javascript
doHomework('math');

// Alerts: Starting my math homework.
```

Now lets add in our callback — as our last parameter in the `doHomework()` function we can pass in `callback`. The callback function is then defined in the second argument of our call to `doHomework()`.

```Javascript
function doHomework(subject, callback) {
  alert(`Starting my ${subject} homework.`);
  callback();
}

doHomework('math', function() {
  alert('Finished my homework');
});
```
As you’ll see, if you type the above code into your console you will get two alerts back to back: Your ‘starting homework’ alert, followed by your ‘finished homework’ alert.

But callback functions don’t always have to be defined in our function call. They can be defined elsewhere in our code like this:

```Javascript
function doHomework(subject, callback) {
  alert(`Starting my ${subject} homework.`);
  callback();
}
function alertFinished(){
  alert('Finished my homework');
}
doHomework('math', alertFinished);
```

This result of this example is exactly the same as the previous example, but the setup is a little different. As you can see, we’ve passed the `alertFinished` function definition as an argument during our `doHomework()` function call!

## A real world example
Last week I published an article on how to [Create a Twitter Bot in 38 lines of code](https://hackernoon.com/build-a-simple-twitter-bot-with-node-js-in-just-38-lines-of-code-ed92db9eb078). The only reason the code in that article works is because of [Twitters API](https://dev.twitter.com/rest/public). When you make requests to an API, you have to wait for the response before you can act on that response. This is a wonderful example of a real-world callback. Here’s what the request looks like:

```Javascript
T.get('search/tweets', params, function(err, data, response) {
  if(!err){
    // This is where the magic will happen
  } else {
    console.log(err);
  }
})
```

* `T.get` simply means we are making a get request to Twitter
* There are three parameters in this request: `‘search/tweets’`, which is the route of our request, `params` which are our search parameters, and then an anonymous function which is our callback.

A callback is important here because we need to wait for a response from the server before we can move forward in our code. We don’t know if our API request is going to be successful or not so after sending our parameters to search/tweets via a get request, we wait. Once Twitter responds, our callback function is invoked. Twitter will either send an `err` (error) object or a `response` object back to us. In our callback function we can use an `if()` statement to determine if our request was successful or not, and then act upon the new data accordingly.


***

[Перевод](https://ru.hexlet.io/blog/posts/javascript-what-the-heck-is-a-callback) выполнен сообществом [Hexlet.io](https://ru.hexlet.io) _Автор: Артем Арбатский_

## Что такое коллбэк?
**Простыми словами:** коллбэк – это функция, которая должна быть выполнена после того, как другая функция завершила выполнение (отсюда и название: callback – функция обратного вызова).

**Чуть сложнее:** В JavaScript функции – это объекты. Поэтому функции могут принимать другие функции в качестве аргументов, а также функции могут возвращать функции в качестве результата. Функции, которые это умеют, называются **функциями высшего порядка**. А любая функция, которая передается как аргумент, называется **callback-функцией**. Чтобы лучше разобраться, давайте посмотрим на примерах, как это выглядит.

## Зачем нам нужны коллбэки?
По одной простой причине – JavaScript это событийно-ориентированный язык. Это значит, что вместо того, чтобы ждать ответа для дальнейшего выполнения программы, JavaScript продолжит выполнение, одновременно ожидая других событий. Давайте разберем простой пример:

```Javascript
function first(){
  console.log(1);
}
function second(){
  console.log(2);
}
first();
second();
```

Как вы и ожидаете, функция `first` выполнится первой, а функция `second` после нее, и в консоли будет выведен следующий результат:

```
// 1
// 2
```

Пока что все понятно. Но что если функция `first` содержит некий код, который не может выполниться немедленно? К примеру, запрос к API, где мы отправляем запрос и должны ждать ответа. Чтобы смоделировать такую ситуацию, мы используем функцию `setTimeout`, которая вызывает функцию после заданного временного промежутка. Мы отсрочим выполнение функции на 500 миллисекунд, как будто бы это запрос к некому API. Теперь код будет выглядеть так:

```Javascript
function first(){
  // Как будто бы запрос к API
  setTimeout( function(){
    console.log(1);
  }, 500 );
}
function second(){
  console.log(2);
}
first();
second();
```

Неважно, понимаете ли вы сейчас, как работает `setTimout()`. Основная идея – теперь мы отложили исполнение команды `console.log(1)` на 500 миллисекунд. И что теперь выведет наша программа?

```Javascript
first();
second();
// 2
// 1
```

Хотя мы по-прежнему вызываем функцию `first` первой, ее вывод появился вторым, после вывода функции `second`. Но JavaScript не нарушает порядок вызова функций, он просто не дожидается ответа от функции `first`, а сразу двигается дальше – к функции `second`.

Зачем я вам это показал? Чтобы вы понимали, нельзя просто вызывать функции в нужном порядке и надеяться, что они в любом случае выполнятся в том же порядке. Коллбэки же позволяют нам быть уверенными в том, что определенный код не начнет исполнение до того момента, пока другой код не завершит исполнение.

## Создаем коллбэк
Хватит болтовни, теперь давайте создадим коллбэк.

Во-первых, откройте консоль разработчика в Google Chrome (_Windows: Ctrl + Shift + J_)(_Mac: Cmd + Option + J_) и введите в консоли следующую функцию:

```Javascript
function doHomework(subject) {
  alert(`Starting my ${subject} homework.`);
}
```

Мы создали функцию `doHomework`. Наша функция принимает одну переменную – название предмета, которым мы будем заниматься. Вызовите функцию, набрав следующий текст в консоли:

```Javascript
doHomework('math');
// Выводит алерт: Starting my math homework.
```

Теперь давайте добавим в определение функции еще один параметр, это и будет наш коллбэк. Затем вызовем ее, определив функцию-callback в качестве аргумента:

```Javascript
function doHomework(subject, callback) {
  alert(`Starting my ${subject} homework.`);
  callback();
}

doHomework('math', function() {
  alert('Finished my homework');
});
```

Если вы введете этот код в консоли, вы получите два алерта один за другим, в первом будет сообщение о том, что выполнение домашнего задания началось (Starting my math homework.), а во втором – что вы закончили выполнять задание (Finished my homework).

Однако коллбэки не обязательно быть определены при вызове функции. Они могут быть определены и в другом месте кода, например, так:

```Javascript
function doHomework(subject, callback) {
  alert(`Starting my ${subject} homework.`);
  callback();
}
function alertFinished(){
  alert('Finished my homework');
}
doHomework('math', alertFinished);
```

Таким образом, результат выполнения этого кода, такой же, как и в предыдущем примере, однако сам код немного другой. Как вы видите, мы передали функцию `alertFinished` как аргумент в функцию `doHomework` при ее вызове.

## Пример из реальной жизни
На прошлой неделе я опубликовал статью [«Создаем бота для Твиттера в 38 строк кода»](https://codeburst.io/build-a-simple-twitter-bot-with-node-js-in-just-38-lines-of-code-ed92db9eb078). Этот код работает благодаря API Твиттера. И когда мы делаем запрос к API, мы должны дождаться ответа до того, как начнем выполнять с этим ответом какие-то действия. Это прекрасный пример того, как в реальной жизни выглядит коллбэк. Вот как выглядит сам запрос:

```Javascript
T.get('search/tweets', params, function(err, data, response) {
  if(!err){
    // Происходит какая-то магия
  } else {
    console.log(err);
  }
})
```

`T.get` просто значит, что мы выполняем get запрос к API Твиттера. В запросе три параметра: `'search/tweets'` – это адрес (роут) запроса, `params` – наши параметры поиска и в конце передается анонимная функция-callback.

Коллбэк здесь нужен, потому что нам нужно дождаться ответа от сервера до того, как приступим к дальнейшему выполнению кода. Мы не знаем, успешным будет наш запрос или нет, поэтому после отправки параметров поиска на `search/tweets` через get-запрос, мы просто ждем. Как только Твиттер ответит, выполнится наша callback-функция. Твиттер отправит нам в качестве ответа или объект err (error – ошибка), или объект response. В коллбэке мы можем через if() проверить, был ли запрос успешным или нет, и затем действовать соответственно.