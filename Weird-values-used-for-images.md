>make a flask endpoint that returns an array of 6 points, each point having a random name, a random value, a short description and a long description. It should be compatible with char.js format

```python
from flask import Flask, jsonify
import random

app = Flask(__name__)

@app.route('/points')
def get_points():
    points = []
    names = ["Point A", "Point B", "Point C", "Point D", "Point E", "Point F"]
    short_descs = ["This is point A", "This is point B", "This is point C", "This is point D", "This is point E", "This is point F"]
    long_descs = ["This is a longer description for point A", "This is a longer description for point B", "This is a longer description for point C", "This is a longer description for point D", "This is a longer description for point E", "This is a longer description for point F"]
    for i in range(6):
        point = {}
        point['label'] = names[i]
        point['value'] = random.randint(1, 10)
        point['short_desc'] = short_descs[i]
        point['long_desc'] = long_descs[i]
        points.append(point)
    return jsonify({'data': points})

if __name__ == '__main__':
    app.run(debug=True)
```


>from those points, create an html list of card in bootstrap.
>each card should have as image the corresponding value of the point



<img width="1198" alt="Screenshot 2023-03-15 at 16 20 32" src="https://user-images.githubusercontent.com/5419714/225563583-f025b855-7252-4229-be20-549c3f875ff2.png">
<img width="932" alt="Screenshot 2023-03-15 at 16 20 58" src="https://user-images.githubusercontent.com/5419714/225563587-a2396555-3b4b-4df1-a619-8c95f8e5720a.png">
