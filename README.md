# secure-password-vault
A simple password manager built with Python and the Cryptography library. It securely encrypts and decrypts passwords using the Fernet algorithm and stores them locally.

from cryptography.fernet import Fernet
import os 

def write_key():
    key = Fernet.generate_key()
    with open('Key.Key','wb') as key_file:
        key_file.write(key)

def load_key():
    file = open('Key.Key',"rb")
    key = file.read()
    file.close()
    return key

if not os.path.exists('Key.Key'):
    write_key()

key = load_key()
fer = Fernet(key)



def view():
    with open('passwords.txt','r') as f:
        for line in f.readlines():
            data = line.rstrip()
            user,passw = data.split('|')
            print("user",user,'| password: ', fer.decrypt(passw.encode()).decode())


def add():
    name = input('Account Nmae')
    pwd = input("Password")

    with open('passwords.txt','a') as f:
        f.write(name + "|"+fer.encrypt(pwd.encode()).decode() + '\n')

while True:
    mode = input("would you like to add a new password or view existing ones(view,add), press q to quit").lower()
    if mode == 'q':
        break
    if mode == 'view':
        view()
    elif mode == 'add':
        add()
    else:
        print("Invalid mode.")
        continue
