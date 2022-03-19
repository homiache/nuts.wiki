# Algorithm of the generator from the task # 3

Let's say we have three iterables as an input for the generator: yellow iterable, red iterable and blue iterable.

![image](https://user-images.githubusercontent.com/100802205/159130233-0cd770a2-f0fb-4ce2-b5f4-4f405626fb79.png)

At first we should create a slice with the first element of each iterable.

![image](https://user-images.githubusercontent.com/100802205/159130283-703ed752-95ff-4250-91fd-337d4cf4a9ee.png)

When the generator's `next` method is called, we check that our slice is not empty and return the min element from the slice.

![image](https://user-images.githubusercontent.com/100802205/159130430-ad98141c-bc94-46f8-9fbd-d91c16ce08d8.png)

Fill the freed space with the next value of the corresponding iterable (yellow). 

![image](https://user-images.githubusercontent.com/100802205/159130518-6259d1f2-a040-4266-8239-b3a823ace16b.png)

When the generator's `next` method is called again do the same. Now everything happens with the red iterable.

![image](https://user-images.githubusercontent.com/100802205/159130682-c885dd99-94a5-4e1f-b235-e2422673614d.png)

And now, when the `next` method is called in a third time we return the latest element of blue iterator. Thats why we decrease the slice. 

![image](https://user-images.githubusercontent.com/100802205/159130980-d4a2e517-9530-4963-bd47-c9da91629efa.png)

Well, we can keep doing these steps until the slice length is zero. 





