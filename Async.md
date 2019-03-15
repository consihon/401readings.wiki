# async
## Error first callbacks

error first callbacks are used in node to standardize the way that we maintain our callback patterns between coders. by sending our errors first, we can make sure that we don't run any needless code that wont ultimately run

## Asynchronous functions

async functions allow multiple things to happen at the same time, we shouldnt use async functions where we need them to depend on eachother

## promises 

these are callbacks that will be completed after an async function is resolved and can be chained together to make  an async function work linearly in a program