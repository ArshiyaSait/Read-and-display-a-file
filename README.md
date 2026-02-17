# Read-and-display-a-file
with open('myfile.txt', 'w') as f:
    f.write('My first file')
with open('myfile.txt', 'a') as f:
    f.write('\nWelcome Everyone')
    f.write('\nAppend Mode')
with open('myfile.txt', 'r') as f:
    print(f.read())

OUTPUT:
My first file
Welcome Everyone
Append Mode

