<!DOCTYPE html>  
<html lang="zh-CN">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>车辆订单提交系统</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            font-family: 'Arial', sans-serif;  
        }  
        .container {  
            max-width: 800px;  
            margin: 50px auto;  
            padding: 30px;  
            background-color: #fff;  
            border-radius: 8px;  
            box-shadow: 0 0 15px rgba(0,0,0,0.1);  
        }  
        h1 {  
            text-align: center;  
            color: #2c3e50;  
            margin-bottom: 30px;  
        }  
        .form-group {  
            margin-bottom: 20px;  
        }  
        label {  
            display: block;  
            margin-bottom: 8px;  
            color: #34495e;  
            font-weight: 500;  
        }  
        input, select {  
            width: 100%;  
            padding: 12px;  
            border: 1px solid #bdc3c7;  
            border-radius: 4px;  
            font-size: 16px;  
        }  
        input:focus, select:focus {  
            outline: none;  
            border-color: #3498db;  
            box-shadow: 0 0 5px rgba(52,152,219,0.3);  
        }  
        #submitBtn {  
            width: 100%;  
            padding: 14px;  
            background-color: #3498db;  
            color: #fff;  
            border: none;  
            border-radius: 4px;  
            font-size: 18px;  
            cursor: pointer;  
            transition: background-color 0.3s;  
        }  
        #submitBtn:hover {  
            background-color: #2980b9;  
        }  
        .success-message {  
            display: none;  
            text-align: center;  
            padding: 15px;  
            background-color: #2ecc71;  
            color: #fff;  
            border-radius: 4px;  
            margin-top: 20px;  
        }  
        .manage-link {  
            display: block;  
            text-align: center;  
            margin-top: 20px;  
            color: #3498db;  
            text-decoration: none;  
        }  
        .manage-link:hover {  
            text-decoration: underline;  
        }  
    </style>  
</head>  
<body>  
    <div class="container">  
        <h1>车辆订单提交</h1>  
        <form id="orderForm">  
            <div class="form-group">  
                <label for="userName">用户姓名</label>  
                <input type="text" id="userName" required placeholder="请输入您的姓名">  
            </div>  
            <div class="form-group">  
                <label for="userPhone">联系电话</label>  
                <input type="tel" id="userPhone" required placeholder="请输入您的手机号码">  
            </div>  
            <div class="form-group">  
                <label for="carType">预订车辆类型</label>  
                <select id="carType" required>  
                    <option value="">请选择车辆类型</option>  
                    <option value="经济型轿车">经济型轿车（5座）</option>  
                    <option value="舒适型轿车">舒适型轿车（5座）</option>  
                    <option value="商务型MPV">商务型MPV（7座）</option>  
                    <option value="SUV">SUV（5座/7座）</option>  
                </select>  
            </div>  
            <div class="form-group">  
                <label for="startPlace">出发地</label>  
                <input type="text" id="startPlace" required placeholder="请输入出发地点">  
            </div>  
            <div class="form-group">  
                <label for="endPlace">目的地</label>  
                <input type="text" id="endPlace" required placeholder="请输入目的地点">  
            </div>  
            <div class="form-group">  
                <label for="bookTime">预订时间</label>  
                <input type="datetime-local" id="bookTime" required>  
            </div>  
            <button type="submit" id="submitBtn">提交订单</button>  
        </form>  
        <div class="success-message" id="successMsg">订单提交成功！可前往管理端查看</div>  
        <a href="car-order-manage.html" class="manage-link">前往订单管理端</a>  
    </div>  
  
    <script>  
        // 订单表单提交逻辑  
        const orderForm = document.getElementById('orderForm');  
        const successMsg = document.getElementById('successMsg');  
  
        orderForm.addEventListener('submit', function(e) {  
            e.preventDefault(); // 阻止页面刷新  
  
            // 获取表单数据  
            const orderData = {  
                id: Date.now(), // 用时间戳作为唯一订单ID  
                userName: document.getElementById('userName').value,  
                userPhone: document.getElementById('userPhone').value,  
                carType: document.getElementById('carType').value,  
                startPlace: document.getElementById('startPlace').value,  
                endPlace: document.getElementById('endPlace').value,  
                bookTime: document.getElementById('bookTime').value,  
                submitTime: new Date().toLocaleString() // 订单提交时间  
            };  
  
            // 从localStorage获取已有订单，无则创建空数组  
            let orders = JSON.parse(localStorage.getItem('carOrders')) || [];  
            orders.push(orderData); // 添加新订单  
  
            // 保存到localStorage  
            localStorage.setItem('carOrders', JSON.stringify(orders));  
  
            // 显示成功提示并重置表单  
            successMsg.style.display = 'block';  
            orderForm.reset();  
  
            // 3秒后隐藏成功提示  
            setTimeout(() => {  
                successMsg.style.display = 'none';  
            }, 3000);  
        });  
    </script>  
</body>  
</html>  
