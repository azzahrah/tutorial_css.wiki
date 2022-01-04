```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script type="module" src="https://unpkg.com/ionicons@5.5.2/dist/ionicons/ionicons.esm.js"></script>
    <script nomodule src="https://unpkg.com/ionicons@5.5.2/dist/ionicons/ionicons.js"></script>

    <style>
        body {
            display: flex;
            align-items: center;
            justify-content: center;
            box-sizing: border-box;
            background: black;
            color: white;
        }

        .navigationx {
            position: relative;
            width: 280px;
            height: 70px;
        }

        .navigationx ul {
            display: flex;
        }

        .navigationx ul li {
            position: relative;
            list-style: none;
            width: 70px;
            height: 70px;
            z-index: 1;
        }

        .navigationx ul li a {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            color: #fff;
            text-align: center;
        }

        .navigationx ul li a .icon {
            position: relative;
            line-height: 75px;
            transition: 0.5s;
            font-size: 30px;
        }

        .navigationx ul li a .text {
            position: absolute;
            font-size: 12px;
            color: #fff;
            bottom: 20px;
            font-weight: 400;
            transition: 0.25s;
            transform: scale(0);
        }

        .navigationx ul li.active a .icon {
            font-size: 20px;
            transform: translateY(-6px);
        }

        .navigationx ul li.active{
            background: red;
            border-radius: 10px;
            box-shadow: 0 10px 20px red;
        }
        .navigationx ul li.active a .text{
            transform: scale(1);
        }

        .navigationx ul li:hover{
            background: rgb(173, 102, 102);
            border-radius: 10px;
            box-shadow: 0 10px 20px rgb(211, 124, 124);
        }

        .navigationx ul li:hover a .text {
            transform: scale(1);
          
        }

        .navigationx ul li:active a .text {
            transform: scale(1);
        }

        /* .navigation ul li:active a .icon {
            font-size: 20px;
            transform: scale(1);
        } */
        /* .indicatorx {
            position: absolute;
            left: 0;
            width: 70px;
            height: 70px;
            background: red;
            border-radius: 10px;
            transition: 0.5s;
        } */

        /* .navigationx ul li:nth-child(1):hover~.indicator {
            background: red;
            transform: translateX(calc(70px * 0));
        }

        .navigationx ul li:nth-child(2):hover~.indicator {
            background: red;
            transform: translateX(calc(70px * 1));
        }

        .navigationx ul li:nth-child(3):hover~.indicator {
            background: red;
            transform: translateX(calc(70px * 2));
        }

        .navigationx ul li:nth-child(4).active~.indicator {
            background: red;
            transform: translateX(calc(70px * 3));
        } */
    </style>
</head>

<body>
    <div class="navigationx">
        <ul>
            <li class="listx">
                <a href="#">
                    <span class="icon">
                        <ion-icon name="analytics-outline"></ion-icon>
                    </span>
                    <span class="text">Trip</span>
                </a>
            </li>
            <li class="listx">
                <a href="#">
                    <span class="icon">
                        <ion-icon name="time-outline"></ion-icon>
                    </span>
                    <span class="text">Hour</span>
                </a>
            </li>
            <li class="listx">
                <a href="#">
                    <span class="icon">
                        <ion-icon name="sparkles-outline"></ion-icon>
                    </span>
                    <span class="text">Park</span>
                </a>
            </li>
            <li class="listx">
                <a href="#">
                    <span class="icon">
                        <ion-icon name="alarm-outline"></ion-icon>
                    </span>
                    <span class="text">Alarm</span>
                </a>
            </li>
        </ul>
        <div class="indicatorx"></div>
    </div>
    <script>
        let list = document.querySelectorAll(".listx");

        function setActiveClass(evt) {
            console.log(evt);
            list.forEach((item) => item.classList.remove("active"));
            this.classList.add("active");
        }
       // list.forEach((item) => item.addEventListener('mouseover', setActiveClass));
        list.forEach((item) => item.addEventListener('click', setActiveClass));

    </script>
</body>

</html>
```