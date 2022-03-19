The generator code can be found here: https://github.com/homiache/nuts/blob/master/ntl/task_03_generator/tests/test_generator.py

Let's say we have three iterables as an input for the generator: yellow iterable, red iterable and blue iterable.

![image](https://user-images.githubusercontent.com/100802205/159130233-0cd770a2-f0fb-4ce2-b5f4-4f405626fb79.png)

At first we should create a slice with the first element of each iterable. So the slice length is 3 (elements).

![image](https://user-images.githubusercontent.com/100802205/159130283-703ed752-95ff-4250-91fd-337d4cf4a9ee.png)

When the generator's `next` method is called, we:

- Check that our slice is not empty. 
- Return the min element from the slice.
- Fill the freed space with the next value of the corresponding iterable (yellow). 

![image](https://user-images.githubusercontent.com/100802205/159131428-4d99e126-ddab-4cc8-9661-80ef92a53726.png)

When the generator's `next` method is called again do the same. Now everything happens with the red iterable.

![image](https://user-images.githubusercontent.com/100802205/159131599-6e426834-4632-4c54-ac47-5709d40aa10f.png)

And now, when the `next` method is called in a third time we return the latest element of blue iterator. Thats why we decrease the slice. 

![image](https://user-images.githubusercontent.com/100802205/159131734-33fc823d-c7bd-40fd-af32-fc348cbd102a.png)

Well, we can keep doing these steps until the slice length is zero. 





