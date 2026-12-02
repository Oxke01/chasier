<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jam</title>

    <style>
        body {
            margin: 0;
            color: rgb(17, 16, 16);
            text-align: center;
            font-family:Verdana;
            /* gambar background*/
            background-image: url(MAYESTIKS.png);
            background-size: cover;
            background-position: center;
            height: 80vh;
            /* rata kiri */
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
            align-items: flex-start;
            padding-left: 10px;
            
        }
        h1 {
            color: rgb(22, 22, 22);
            margin-bottom: 5px;
            text-shadow: 2px 2px 0 rgb(247, 243, 243),
                 4px 4px 0 gray;
        }
        #jam {
            margin-top: 5px;
            text-shadow: 2px 2px 0 rgb(247, 243, 243),
                 4px 4px 0 gray;
        }

    </style>
    <h1>JAM SEKARANG</h1>
    <div id="jam" style="font-size: 100px;">00:00:00</div>
    <script>
        function updateJam() {
            let sekarang = new Date();

            let jam = sekarang.getHours();
            let menit = sekarang.getMinutes();
            let detik = sekarang.getSeconds();
            // note tambahan angka //
            jam = jam <10? "0" + jam : jam;
            menit = menit <10? "0" + menit : menit;
            detik = detik <10? "0" + detik : detik;
            document.getElementById("jam").innerHTML = 
    jam + ":" + menit + ":" + detik;
        }
        setInterval(updateJam,1000);
        updateJam();
    </script>
  
</body>
</html>
