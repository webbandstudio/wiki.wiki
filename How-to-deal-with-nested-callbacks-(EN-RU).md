# How to deal with nested callbacks and avoid “callback hell” / Как избавиться от вложенных коллбэков: рассматриваем на примере приготовления гамбургера

[Topic](https://www.freecodecamp.org/news/how-to-deal-with-nested-callbacks-and-avoid-callback-hell-1bc8dc4a2012/) of [Zell Liew](https://www.freecodecamp.org/news/author/zellwk/) from [FreeCodeCamp.org](https://www.freecodecamp.org/news/how-to-deal-with-nested-callbacks-and-avoid-callback-hell-1bc8dc4a2012/)

## JavaScript is a strange language. Once in a while, you have to deal with a callback that’s in another callback that’s in yet another callback.

People affectionately call this pattern the _callback hell_.

It kinda looks like this:

```Javascript
firstFunction(args, function() {
  secondFunction(args, function() {
    thirdFunction(args, function() {
      // And so on…
    });
  });
});
```

This is JavaScript for you. It’s mind-boggling to see nested callbacks, but I don’t think it’s a “hell”. The “hell” can be manageable if you know what to do with it.

## On callbacks

I assume you know what callbacks are if you’re reading this article. If you don’t, please read [this article](https://zellwk.com/blog/callbacks/) for an introduction to callbacks before continuing. There, we talk about what callbacks are and why you use them in JavaScript.

## Solutions to callback hell
There are four solutions to callback hell:

1. Write comments
2. Split functions into smaller functions
3. Using Promises
4. Using Async/await

Before we dive into the solutions, let’s construct a callback hell together. Why? Because it’s too abstract to see `firstFunction`, `secondFunction`, and `thirdFunction`. We want to make it concrete.

## Constructing a callback hell
Let’s imagine we’re trying to make a burger. To make a burger, we need to go through the following steps:

1. Get ingredients (we’re gonna assume it’s a beef burger)
2. Cook the beef
3. Get burger buns
4. Put the cooked beef between the buns
5. Serve the burger

If these steps are synchronous, you’ll be looking at a function that resembles this:

```Javascript
const makeBurger = () => {
  const beef = getBeef();
  const patty = cookBeef(beef);
  const buns = getBuns();
  const burger = putBeefBetweenBuns(buns, beef);
  return burger;
};

const burger = makeBurger();
serve(burger);
```

However, in our scenario, let’s say we can’t make the burger ourselves. We have to instruct a helper on the steps to make the burger. After we instruct the helper, we have to WAIT for the helper to finish before we begin the next step.

If we want to wait for something in JavaScript, we need to use a callback. To make the burger, we have to get the beef first. We can only cook the beef after we get the beef.

```Javascript
const makeBurger = () => {
  getBeef(function(beef) {
    // We can only cook beef after we get it.
  });
};
```

To cook the beef, we need to pass `beef` into the `cookBeef` function. Otherwise, there’s nothing to cook! Then, we have to wait for the beef to get cooked.

Once the beef gets cooked, we get buns.

```Javascript
const makeBurger = () => {
  getBeef(function(beef) {
    cookBeef(beef, function(cookedBeef) {
      getBuns(function(buns) {
        // Put patty in bun
      });
    });
  });
};
```

After we get the buns, we need to put the patty between the buns. This is where a burger gets formed.

```Javascript
const makeBurger = () => {
  getBeef(function(beef) {
    cookBeef(beef, function(cookedBeef) {
      getBuns(function(buns) {
        putBeefBetweenBuns(buns, beef, function(burger) {
            // Serve the burger
        });
      });
    });
  });
};
```

Finally, we can serve the burger! But we can’t return `burger` from `makeBurger` because it’s asynchronous. We need to accept a callback to serve the burger.

```Javascript
const makeBurger = nextStep => {
  getBeef(function (beef) {
    cookBeef(beef, function (cookedBeef) {
      getBuns(function (buns) {
        putBeefBetweenBuns(buns, beef, function(burger) {
          nextStep(burger)
        })
      })
    })
  })
}

// Make and serve the burger
makeBurger(function (burger) => {
  serve(burger)
})
```

(I had fun making this callback hell example 😆).

## First solution to callback hell: Write comments
The `makeBurger` callback hell is simple to understand. We can read it. It just… doesn’t look nice.

If you’re reading `makeBurger` for the first time, you may think “Why the hell do we need so many callbacks to make a burger? It doesn’t make sense!”.

In such a case, you’d want to leave comments to explain your code.

```Javascript
// Makes a burger
// makeBurger contains four steps:
//   1. Get beef
//   2. Cook the beef
//   3. Get buns for the burger
//   4. Put the cooked beef between the buns
//   5. Serve the burger (from the callback)
// We use callbacks here because each step is asynchronous.
//   We have to wait for the helper to complete the one step
//   before we can start the next step

const makeBurger = nextStep => {
  getBeef(function(beef) {
    cookBeef(beef, function(cookedBeef) {
      getBuns(function(buns) {
        putBeefBetweenBuns(buns, beef, function(burger) {
          nextStep(burger);
        });
      });
    });
  });
};
```

Now, instead of thinking “wtf?!” when you see the callback hell, you get an understanding of why it has to be written this way.

## Second solution to callback hell: Split the callbacks into different functions
Our callback hell example is already an example of this. Let me show you the step-by-step imperative code and you’ll see why.

For `getBeef`, our first callback, we have to go to the fridge to get the beef. There are two fridges in the kitchen. We need to go to the right fridge.

```Javascript
const getBeef = nextStep => {
  const fridge = leftFright;
  const beef = getBeefFromFridge(fridge);
  nextStep(beef);
};
```

To cook beef, we need to put the beef into an oven; turn the oven to 200 degrees, and wait for twenty minutes.

```Javascript
const cookBeef = (beef, nextStep) => {
  const workInProgress = putBeefinOven(beef);
  setTimeout(function() {
    nextStep(workInProgress);
  }, 1000 * 60 * 20);
};
```

Now imagine if you have to write each of these steps in `makeBurger`… you’ll probably faint from the sheer amount of code!

For a concrete example on splitting callbacks into smaller functions, you can read [this small section](https://zellwk.com/blog/callbacks#callback-hell) in my callback article.

##Third solution to callback hell: Use promises
I’m going to assume you know what promises are. If you don’t, please [read this article](https://zellwk.com/blog/js-promises/).

Promises can make callback hell much easier to manage. Instead of the nested code you see above, you’ll have this:

```Javascript
const makeBurger = () => {
  return getBeef()
    .then(beef => cookBeef(beef))
    .then(cookedBeef => getBuns(beef))
    .then(bunsAndBeef => putBeefBetweenBuns(bunsAndBeef));
};

// Make and serve burger
makeBurger().then(burger => serve(burger));
```

If you take advantage of the single-argument style with promises, you can tweak the above to this:

```Javascript
const makeBurger = () => {
  return getBeef()
    .then(cookBeef)
    .then(getBuns)
    .then(putBeefBetweenBuns);
};

// Make and serve burger
makeBurger().then(serve);
```

Much easier to read and manage.

But the question is how do you convert callback-based code into promise-based code.

## Converting callbacks to promises
To convert callbacks into promises, we need to create a new promise for each callback. We can `resolve` the promise when the callback is successful. Or we can `reject` the promise if the callback fails.

```Javascript
const getBeefPromise = _ => {
  const fridge = leftFright;
  const beef = getBeefFromFridge(fridge);
  
  return new Promise((resolve, reject) => {
    if (beef) {
      resolve(beef);
    } else {
      reject(new Error(“No more beef!”));
    }
  });
};

const cookBeefPromise = beef => {
  const workInProgress = putBeefinOven(beef);
  
  return new Promise((resolve, reject) => {
    setTimeout(function() {
      resolve(workInProgress);
    }, 1000 * 60 * 20);
  });
};
```

In practice, callbacks would probably be written for you already. If you use Node, each function that contains a callback will have the same syntax:

1. The callback would be the last argument
2. The callback will always have two arguments. And these arguments are in the same order. (Error first, followed by whatever you’re interested in).

```Javascript
// The function that’s defined for you
const functionName = (arg1, arg2, callback) => {
  // Do stuff here
  callback(err, stuff);
};

// How you use the function
functionName(arg1, arg2, (err, stuff) => {
  if (err) {
  console.error(err);
  }
  // Do stuff
});
```

If your callback has the same syntax, you can use libraries like ES6 Promisify or Denodeify (de-node-ify) that callback into a promise. If you use Node v8.0 and above, you can use util.promisify.

All three of them work. You can choose any library to work with. There are slight nuances between each method, though. I’ll leave you to check their documentation for how-tos.

## Fourth solution to callback hell: Use asynchronous functions
To use asynchronous functions, you need to know two things first:

1. How to convert callbacks into promises (read above)
2. How to use asynchronous functions ([read this](https://zellwk.com/blog/async-await) if you need help).

With asynchronous functions, you can write `makeBurger` as if it’s synchronous again!

```Javascript
const makeBurger = async () => {
  const beef = await getBeef();
  const cookedBeef = await cookBeef(beef);
  const buns = await getBuns();
  const burger = await putBeefBetweenBuns(cookedBeef, buns);
  return burger;
};

// Make and serve burger
makeBurger().then(serve);
```

There’s one improvement we can make to the `makeBurger` here. You can probably get two helpers to `getBuns` and `getBeef` at the same time. This means you can `await` them both with `Promise.all`.

```Javascript
const makeBurger = async () => {
  const [beef, buns] = await Promise.all(getBeef, getBuns);
  const cookedBeef = await cookBeef(beef);
  const burger = await putBeefBetweenBuns(cookedBeef, buns);
  return burger;
};

// Make and serve burger
makeBurger().then(serve);
```

(Note: You can do the same with Promises… but the syntax isn’t as nice and as clear as async/await functions).

***

[Перевод](https://ru.hexlet.io/blog/posts/kak-izbavitsya-ot-vlozhennyh-kollbekov-rassmatrivaem-na-primere-prigotovleniya-gamburgera) выполнен сообществом [Hexlet.io](https://hexlet.io). _Автор: Дмитрий Дементий_

В JavaScript есть странные вещи. Одна из них — обратный вызов, который находится в обратном вызове, который находится в обратном вызове. На английском языке это называется callback hell или ад обратных вызовов. Статья поможет справиться с этой проблемой и писать код понятнее.

## Что такое обратные вызовы: функции, которые выполняются после выполнения других функций
Обратный вызов или коллбэк (англ. callback) — функция, которая выполняется после выполнения другой функции. Если вы не понимаете, о чем речь, прочитайте [статью об обратных вызовах](https://github.com/webbandstudio/wiki/wiki/Callback-in-JS-(EN-RU)), а потом возвращайтесь к этому материалу.

## В чём проблема вложенных коллбэков: код становится непонятным
Вложенные обратные вызовы выглядят так:

```Javascript
firstFunction(args, function() {
  secondFunction(args, function() {
    thirdFunction(args, function() {
      // И так далее...
    });
  });
});
```

За такие конструкции мы ~~любим~~ недолюбливаем JavaScript. Вложенные коллбэки буквально сбивают с толку и взрывают мозг. Но эта проблема решается.

## Как избегать вложенных вызовов: четыре рецепта
Сначала просто посмотрим на варианты решения проблемы без углубления в детали. Вот четыре способа вырваться из ада вложенных коллбэков:

1. Комментируйте код.
2. Разделяйте большие функции на несколько маленьких.
3. Используйте промисы.
4. Используйте async/await.

Но прежде чем разбираться с каждым способом, давайте создадим свой callback hell. Это нужно, чтобы почувствовать боль вложенных обратных вызовов.

## Делаем больно: откуда берутся вложенные коллбэки
Представьте, что готовите гамбургер. Вот алгоритм приготовления:

1. Купить ингредиенты.
2. Приготовить говядину.
3. Достать булочки.
4. Положить говядину между булочками.
5. Подать гамбургер.

Давайте опишем приготовление гамбургера с помощью JavaScript:

```Javascript
const makeBurger = () => {
  const beef = getBeef();
  const patty = cookBeef(beef);
  const buns = getBuns();
  const burger = putBeefBetweenBuns(buns, putty);
  return burger;
};

const burger = makeBurger();
serve(burger);
```

Теперь представьте, что учите ребенка делать гамбургер. Вы инструктируете маленького помощника, то есть объясняете ему каждый шаг алгоритма. После каждой инструкции вы ждете, пока маленький повар выполнит её. Только после этого вы переходите к следующему шагу.

В JavaScript ожидание выражается с помощью коллбэков. Чтобы приготовить гамбургер, сначала нам надо отварить говядину. Но мы сможем положить мясо в кастрюлю только после того, как купим его магазине.

```Javascript
const makeBurger = () => {
  getBeef((beef) => {
    // Приготовить говядину можно после того, как мы её купили. 
  });
}; 
```

Теперь смешиваем русский язык и JavaScript. Чтобы приготовить говядину, нужно передать аргумент `beef` в функцию `cookBeef`. Если не сделать этого, функции `cookBeef` будет нечего готовить. Когда говядина готова, можем достать булочки.

```Javascript
const makeBurger = () => {
  getBeef((beef) => {
    cookBeef(beef, (cookedBeef) => {
      getBuns((buns) => {
        // Достаем булочки
      });
    });
  });
};
```

Когда это сделано, можем положить мясо и остальную начинку между булочками.

```Javascript
const makeBurger = () => {
  getBeef((beef) => {
    cookBeef(beef, (cookedBeef) => {
      getBuns((buns) => {
        putBeefBetweenBuns(buns, cookedBeef, (burger) => {
          // Добавляем начинку
        });
      });
    });
  });
};
```

Наконец гамбургер готов. Но мы пока не можем вернуть `burger` из `makeBurger`, так как функция асинхронная. Чтобы подать блюдо на стол, нужно использовать обратный вызов.

```Javascript
const makeBurger = (nextStep) => {
  getBeef((beef) => {
    cookBeef(beef, (cookedBeef) => {
      getBuns((buns) => {
        putBeefBetweenBuns(buns, cookedBeef, (burger) => {
          nextStep(burger);
        });
      });
    });
  });
};

// Делаем и подаем на стол гамбургер
makeBurger((burger) => {
  serve(burger);
});
```

Ну что, еще хотите гамбургер, или вложенные коллбэки испортили аппетит и настроение? Давайте посмотрим на способы решения проблемы, может, это вас тонизирует.

## Первое решение: комментируйте код
Функцию `makeBurger` из примера выше легко понять, так как это достаточно простой случай. Эта функция просто не очень элегантная. Но новичка она может заставить задуматься. Если вы недавно изучаете программирование и сразу не понимаете, что происходит в коде, постарайтесь объяснить происходящее с помощью комментариев.

```Javascript
// Функция описывает алгоритм приготовления гамбургера
// makeBurger состоит из пяти шагов:
//   1. Покупка ингредиентов
//   2. Приготовление говядины
//   3. Приготовление булочек
//   4. Добавление начинки в булочки
//   5. Подачи гамбургера (обратный вызов)
// Каждый шаг алгоритма асинхронный, поэтому нужно использовать коллбэки.
//   Мы ждем, пока маленький помощник выполнит текущий шаг,
//   после этого приступаем к следующему шагу

const makeBurger = (nextStep) => {
  getBeef((beef) => {
    cookBeef(beef, (cookedBeef) => {
      getBuns((buns) => {
        putBeefBetweenBuns(buns, cookedBeef, (burger) => {
          nextStep(burger);
        });
      });
    });
  });
};
```

Комментарии объясняют вам или другому разработчику, что происходит в коде. Кто-то благодаря этим пояснениям поймет функцию и не бросит программирование.

## Второе решение: разделяйте большие функции на несколько маленьких
В функции `makeBurger` из нашего примера этот подход уже реализован. Разберем этот момент подробнее. Чтобы выполнить `getBeef`, первый коллбэк, вам надо сходить за говядиной в магазин. Ну, или пойти на кухню и достать мясо из холодильника. Представьте, что на кухне два холодильника. Нужно выбрать правильный — тот, в котором лежит говядина. Выразим это с помощью кода.

```Javascript
const getBeef = (nextStep) => {
  const fridge = leftFright;
  const beef = getBeefFromFridge(fridge);
  nextStep(beef);
};
```

Чтобы приготовить говядину, нужно положить её в духовку, установить температуру 200 °C и включить таймер на 20 минут. Вот код:

```Javascript
const cookBeef = (beef, nextStep) => {
  const workInProgress = putBeefinOven(beef);
  setTimeout(() => {
    nextStep(workInProgress);
  }, 1000 * 60 * 20);
};
```

Теперь представьте, что эти шаги описываются в функции `makeBurger`. У вас не просто пропадет аппетит. Вы возненавидите гамбургеры и JavaScript.

Запомните этот принцип: функции с вложенными коллбэками надо разделять на несколько маленьких функций.

## Третье решение: используйте промисы
Промисы решают проблему вложенных обратных вызовов. Посмотрите на код:

```Javascript
const makeBurger = () => getBeef()
  .then(beef => cookBeef(beef))
  .then(cookedBeef => getBuns(cookedBeef))
  .then(bunsAndBeef => putBeefBetweenBuns(bunsAndBeef));

// Делаем и подаем гамбургер
makeBurger().then(burger => serve(burger));
```

Алгоритм приготовления гамбургера можно выразить ещё проще, если использовать промисы с одним аргументом:

```Javascript
const makeBurger = () => getBeef()
  .then(cookBeef)
  .then(getBuns)
  .then(putBeefBetweenBuns);

// Make and serve burger
makeBurger().then(serve);
```

Код стал понятнее. Давайте посмотрим, как превратить функцию с вложенными коллбэками в промисы.

## Как заменить функцию с коллбэками на промисы
Чтобы решить задачу, нужно вместо каждого обратного вызова записать промис. Когда коллбэк успешно завершается, промис выполняется с результатом `resolve`. Если коллбэк не выполняется, получаем ошибку `reject`.

```Javascript
const getBeefPromise = (_) => {
  const fridge = leftFright;
  const beef = getBeefFromFridge(fridge);
  return new Promise((resolve, reject) => {
    if (beef) {
      resolve(beef);
    } else {
      reject(new Error('Говядина больше не нужна!'));
    }
  });
};

const cookBeefPromise = (beef) => {
  const workInProgress = putBeefinOven(beef);
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(workInProgress);
    }, 1000 * 60 * 20);
  });
};
```

Если вы используете Node, все функции с обратными вызовами имеют одинаковый синтаксис:

1. Коллбэк передается в качестве последнего аргумента.
2. Коллбэк всегда принимает два аргумента.
3. Аргументы принимаются в одном порядке: сначала обработка ошибки, затем выполнение действия.

```Javascript
// Определение функции
const functionName = (arg1, arg2, callback) => {
  // Какое-то действие
  callback(err, stuff);
};

// Использование функции
functionName(arg1, arg2, (err, stuff) => {
  if (err) {
    console.error(err);
  }
  // Какое-то действие
});
```

Одинаковый синтаксис коллбэков позволяет использовать библиотеки типа ES6 Promisify или Denodeify. Если вы пользуетесь версией Node 8.0 и выше, можно применять библиотеку util.promisify. Эти инструменты конвертируют коллбэки в промисы.

## Четвертое решение: используйте асинхронные функции
Чтобы использовать четвертое решение, нужно понимать следующие вещи:

1. Как превращать коллбэки в промисы. Этому посвящен предыдущий раздел.
2. Как работать с асинхронными функциями. Информацию можно найти в курсе «Асинхронное программирование», ссылка выше.

Давайте посмотрим на асинхронную функцию `makeBurger`.

```Javascript
const makeBurger = async () => {
  const beef = await getBeef();
  const cookedBeef = await cookBeef(beef);
  const buns = await getBuns();
  const burger = await putBeefBetweenBuns(cookedBeef, buns);
  return burger;
};

// Готовим и подаем гамбургер
makeBurger().then(serve);
```

Этот код можно улучшить. Представьте, что у вас два маленьких помощника. Один из них выполняет действие `getBuns`, то есть достает булочки. Второй выполняет `getBeef`, то есть достает из холодильника говядину. Вы ждете (`await`) каждого помощника (`Promise.all`).

```Javascript
const makeBurger = async () => {
  const [beef, buns] = await Promise.all(getBeef, getBuns);
  const cookedBeef = await cookBeef(beef);
  const burger = await putBeefBetweenBuns(cookedBeef, buns);
  return burger;
};

// Make and serve burger
makeBurger().then(serve);
```

Да, то же самое можно записать с помощью промисов. Но синтаксис async/await более понятный.