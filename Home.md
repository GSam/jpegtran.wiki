Welcome to the jpegtran wiki!


```python
ir = ''
for coords in coord_array:
    if ir != '':
        ir += ' '
    ir += '%d %d %d %d %d %d' % (int(coords['dx']), int(coords['dy']),
                                 int(coords['sx']), int(coords['sy']),
                                 int(coords['sw']), int(coords['sh']))


jpegtran decoded.jpg decoded_final.jpg
ir += "\n"
print ir
subprocess.Popen(['jpegtran', 'decoded.jpg', 'decoded_final.jpg'],
                 stderr=subprocess.PIPE, stdin=subprocess.PIPE).communicate(ir)
```
