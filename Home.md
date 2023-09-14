<!DOCTYPE html>
<html>
<head>
    <title>Titre du tableau</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }
        
        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: left;
        }
        
        thead {
            background-color: #f2f2f2;
        }
        
        tbody tr:nth-child(even) {
            background-color: #f9f9f9;
        }
        
        tbody tr:hover {
            background-color: #e6e6e6;
        }
    </style>
</head>
<body>
    <table>
        <thead>
            <tr>
                <th>Année</th>
                <th>Album</th>
                <th>Titre Vedette</th>
                <th>Artistes avec lesquels il a joué</th>
                <th>Label</th>
                <th>Genre</th>
                <th>Durée</th>
                <th>Lien YouTube</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1984</td>
                <td>Flex-Able</td>
                <td>Little Green Men</td>
                <td>Steve Vai</td>
                <td>Akashic</td>
                <td>Rock, Instrumental</td>
                <td>60 min</td>
                <td><a href="https://www.youtube.com/watch?v=_Sz1p1wbReg">Lien YouTube</a></td>
            </tr>
            <tr>
                <td>1986</td>
                <td>Passion and Warfare</td>
                <td>For the Love of God</td>
                <td>-</td>
                <td>Relativity</td>
                <td>Rock, Instrumental</td>
                <td>6 min</td>
                <td><a href="https://www.youtube.com/watch?v=9IrWy9dO4a0">Lien YouTube</a></td>
            </tr>
            <tr>
                <td>1990</td>
                <td>Alien Love Secrets</td>
                <td>Tender Surrender</td>
                <td>-</td>
                <td>Relativity</td>
                <td>Rock, Instrumental</td>
                <td>5 min</td>
                <td><a href="https://www.youtube.com/watch?v=JJVU3JZnJ9k">Lien YouTube</a></td>
            </tr>
            <!-- Ajoutez les autres lignes du tableau selon votre structure -->
        </tbody>
    </table>
</body>
</html>