The Non-Database way
---
As one can imagine, ``userIdentities.js`` is a file that makes Andrew have a greater understanding of who people are. Sounds promising, doesn't it?

So then how does it work, you might ask?

Well, let's take a look at this code for example:

```js 
    {
        id: '123',
        usernames: ['username', 'nickname'],
        displayName: 'name the bot should use',
        isCreator: false,
        isGod: false,
        traits: ['human', 'not stupid'],
    },
```

Unless you happen to be helping with the bot (which more than likely you aren't), you don't really need the ``isCreator`` variable in the section. Same with the ``isGod`` variable. 

But regardless, you should change the variables to what you want. For example, I'm Griffith and I'm his Falconian god:

```dotenv
    {
        id: '123',
        usernames: ['Griffith', 'Femto'],
        displayName: 'Griffith',
        isGod: true,
        traits: ['human', 'femboy'],
    },
```
So then if a user's username is Griffith, he'd call that user Griffith God, because the ``isGod`` variable is set to true. And I imagine you'd be able to guess what'd happen if the ``isGod`` variable is set to false, OR if you just remove the variable itself? (which you should do unless you specifically want him to call them a God,)

Of course, he'd just call them 'Griffith' by itself! 

But anyways, now you'd need the userid. To find that, you must open Discord's settings, head to advanced, and turn on Developer Mode.

![advanced](https://github.com/user-attachments/assets/7496fce2-df42-4568-8577-b54dd901ef31)

Afterwards, you'd need to right click the user you wanna get the ID of, and simply press ``Copy User ID``

![userid](https://github.com/user-attachments/assets/4e9cd42e-f104-463e-bf7b-9244acb182d1)

And then paste it in the ``id`` line! Simple as!

```dotenv
    {
        id: '12345678912345678',
        usernames: ['Griffith', 'Femto'],
        displayName: 'Griffith',
        isGod: true,
        traits: ['human', 'femboy'],
    },
```

And thus you should be golden! Here's how he'd respond with that in mind:

![drewresponse](https://github.com/user-attachments/assets/6ef3bbcd-72f2-4676-bd8b-16bb24b1cb99)

Extra: 

![tuff](https://github.com/user-attachments/assets/dda9be55-212c-467c-b82e-af619477701a)

Normally you won't need to specifically ask him for the traits, but since Griffith is also someone he idolizes, it was necessary. 

For other users, yeah he'd likely already mention their traits by just asking who they are.