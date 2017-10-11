# How Cloud Wallet Login works

The cloud wallet login works by generating private keys from a seed word containing your account name, something called the *role*, and your password. Roles in Bitshares are what distinguishes the different types of keys: __active__, __owner__ and __memo__. So to generate private keys using the cloud wallet login, the code looks like this:

```
seed = accountName + role + password;
privKey = PrivateKey.fromSeed(seed);
```

Below you can see the different public keys that define the authorities of the account `svk-pass`. These public keys belong to private keys that were generated from a password as explained above.

![image](https://user-images.githubusercontent.com/6890015/31424416-5b6bf3a8-ae5a-11e7-8b69-a94a9b26aca7.png)

## Changing the password
So in order to change your password, you need to actually add new keys and then remove the old keys. This will probably be made easier in the future, but currently in the GUI it needs to done in steps.

### Step 1: Save your old memo key (optional)
When you replace the memo key you will not be able to decode old memos, so if you have a lot of those I recommend saving the old memo private key. Go to Account -> Permissions -> Memo key, then click the little key symbol to open up the private key viewer. Click show, unlock your wallet if necessary, then write down the private key somewhere.

![image](https://user-images.githubusercontent.com/6890015/31424979-6f175cf0-ae5d-11e7-82a4-962a3320c5e5.png)

### Step 2: Adding new keys
In order to add new keys, open any reference client such as https://bitshares.org/wallet or the light client, log in, then go to Account -> Permissions -> Cloud Wallet.

Scroll down, then enter your desired new password or use the auto-generated password if you like, then click USE for each of the keys generated, then click publish and confirm the transaction.

![image](https://user-images.githubusercontent.com/6890015/31425078-fc4da5a2-ae5d-11e7-81f2-53b215bc707a.png)

### Step 3: Removing the old keys
Your account will now have two active and two owner keys as you can see below.

![image](https://user-images.githubusercontent.com/6890015/31424698-f3a77c18-ae5b-11e7-8b77-a5536120f5f1.png)

In order to remove access using your old password, you need to remove the keys corresponding to that password. Log out, then log back in __with your new password__. Go to Account -> Permissions -> Active.

You will see the two public keys, the one that is "yours", meaning it belongs to your currently used password, is colored in light blue. You want to keep only this key!

Click remove next to the plainly colored key, in this case `BTS5jZUvLJpXQytQqzvLSo5rjmNpUazhdp2qFenC8EHXhpbjPAiSE`.

![image](https://user-images.githubusercontent.com/6890015/31425165-5e45f8d6-ae5e-11e7-8e3b-bc8aaa9a8a56.png)

Now go to the Owner tab and do the same for the old owner key, then click publish and confirm the transaction.

![image](https://user-images.githubusercontent.com/6890015/31425285-e0a1a3f2-ae5e-11e7-9a97-6b24521e0082.png)

### Verify the password
You can verify the password has changed by logging out then logging back in. Your old password should no longer work, only the new one. In Cryptofresh, the final result looks like this:

![image](https://user-images.githubusercontent.com/6890015/31425309-04bc477e-ae5f-11e7-8f9a-f5e829838d3e.png)
