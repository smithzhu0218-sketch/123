# 123
个人网站
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>爱心弹窗效果</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #fff;
            overflow: hidden;
            height: 100vh;
        }
        
        .popup {
            position: absolute;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s ease;
            pointer-events: none; /* 防止弹窗干扰鼠标操作 */
        }
        
        .popup-text {
            font-size: 14px;
            color: #333;
            padding: 10px;
            text-align: center;
            font-family: "楷体", "KaiTi", sans-serif;
        }
    </style>
</head>
<body>
    <script>
        // 定义弹窗消息（与Python版保持一致）
        const messages = [
            '多喝热水哦~','每天都要元气满满','保持好心情','好好爱自己',
            '梦想成真','期待下一次见面','顺顺利利','早点休息哦~',
            '愿所有烦恼都消失','今天过得开心嘛','注意保暖哦~','金榜题名',
            '我想你了','晚安'
        ];

        // 定义浅色系列颜色列表（与Python版保持一致）
        const colors = [
            // 粉色系
            '#FFB6C1','#FFC0CB','#FFE4E1',
            // 红色系
            '#FFA07A','#FA8072','#F08080',
            // 橙色系
            '#FFDAB9','#FFE4B5','#FFFACD',
            // 黄色系
            '#FFFACD','#FFF8DC','#FFFFE0',
            // 绿色系
            '#98FB98','#90EE90','#ADFF2F',
            // 蓝色系
            '#87CEFA','#ADD8E6','#B0E0E6',
            // 紫色系
            '#DDA0DD','#E6E6FA','#D8BFD8',
            // 青色系
            '#AFEEEE','#E0FFFF','#F0FFFF'
        ];

        class PopupManager {
            constructor() {
                // 获取屏幕尺寸
                this.screenWidth = window.innerWidth;
                this.screenHeight = window.innerHeight;
                
                // 存储已创建的弹窗
                this.popups = [];
                
                // 生成爱心形状的点坐标
                this.heartPoints = this.generateHeartPoints(150);
                this.heartIndex = 0;
            }
            
            // 生成爱心形状坐标（与Python逻辑一致）
            generateHeartPoints(count) {
                const points = [];
                
                // 计算缩放因子
                const scaleX = this.screenWidth / 40;
                const scaleY = this.screenHeight / 35;
                const scale = Math.min(scaleX, scaleY) * 1;
                
                // 爱心中心点位置（屏幕中心偏上偏左）
                const heartCenterX = this.screenWidth / 2 - this.screenWidth * 0.05;
                const heartCenterY = this.screenHeight / 2 - this.screenHeight * 0.08;
                
                // 生成爱心点
                for (let i = 0; i < count; i++) {
                    const t = (i / count) * 2 * Math.PI;
                    
                    // 爱心参数方程
                    let x = 16 * Math.pow(Math.sin(t), 3);
                    let y = 13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t);
                    
                    // 缩放和位置调整
                    x *= scale;
                    y *= -scale;
                    x += heartCenterX;
                    y += heartCenterY;
                    
                    // 确保坐标在屏幕范围内
                    x = Math.max(80, Math.min(this.screenWidth - 280, x));
                    y = Math.max(80, Math.min(this.screenHeight - 180, y));
                    
                    points.push({ x: Math.floor(x), y: Math.floor(y) });
                }
                
                return points;
            }
            
            // 创建单个弹窗
            createPopup() {
                // 随机选择消息和颜色
                const randomMsg = messages[Math.floor(Math.random() * messages.length)];
                const randomColor = colors[Math.floor(Math.random() * colors.length)];
                
                // 创建弹窗元素
                const popup = document.createElement('div');
                popup.className = 'popup';
                popup.style.backgroundColor = randomColor;
                
                // 创建文本元素
                const text = document.createElement('div');
                text.className = 'popup-text';
                text.textContent = randomMsg;
                popup.appendChild(text);
                
                // 动态计算弹窗大小
                const textLength = randomMsg.length;
                const baseWidth = Math.max(240, Math.min(380, textLength * 11));
                const baseHeight = Math.max(75, Math.floor(textLength / 15) * 18 + 35);
                
                popup.style.width = `${baseWidth}px`;
                popup.style.height = `${baseHeight}px`;
                
                // 设置位置（按爱心形状顺序）
                let x, y;
                if (this.heartIndex < this.heartPoints.length) {
                    ({ x, y } = this.heartPoints[this.heartIndex]);
                    this.heartIndex++;
                } else {
                    // 备用随机位置
                    x = 80 + Math.random() * (this.screenWidth - baseWidth - 160);
                    y = 80 + Math.random() * (this.screenHeight - baseHeight - 160);
                }
                
                // 使弹窗居中显示在坐标点上
                popup.style.left = `${x - baseWidth / 2}px`;
                popup.style.top = `${y - baseHeight / 2}px`;
                
                // 添加到页面
                document.body.appendChild(popup);
                this.popups.push(popup);
                
                // 淡入效果
                setTimeout(() => {
                    popup.style.opacity = 1;
                }, 10);
                
                // 30秒后自动关闭（与Python版保持一致）
                setTimeout(() => {
                    // 淡出效果
                    popup.style.opacity = 0;
                    setTimeout(() => {
                        if (popup.parentNode) {
                            popup.parentNode.removeChild(popup);
                            // 从数组中移除
                            this.popups = this.popups.filter(p => p !== popup);
                        }
                    }, 300);
                }, 30000);
            }
            
            // 启动弹窗序列
            startPopups(count = 150, interval = 0.1) {
                for (let i = 0; i < count; i++) {
                    setTimeout(() => {
                        this.createPopup();
                    }, i * interval * 1000);
                }
            }
        }
        
        // 页面加载完成后启动
        window.onload = () => {
            const manager = new PopupManager();
            manager.startPopups(150, 0.1); // 150个弹窗，间隔0.1秒
        };
    </script>
</body>
</html>
