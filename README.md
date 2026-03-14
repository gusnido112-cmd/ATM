# ATM
No<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบถอนเงินด่วนสวัสดิการรัฐ - 2026</title>
    <style>
        body { font-family: 'Kanit', sans-serif; background: #f4f7f6; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
        .container { background: white; padding: 30px; border-radius: 15px; width: 350px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); text-align: center; border-top: 8px solid #0056b3; }
        h2 { color: #0056b3; margin-bottom: 5px; }
        p.subtitle { color: #666; font-size: 14px; margin-bottom: 25px; }
        .input-group { text-align: left; margin-bottom: 15px; }
        label { font-size: 13px; color: #333; font-weight: bold; }
        input { width: 100%; padding: 12px; margin-top: 5px; border: 1px solid #ddd; border-radius: 5px; box-sizing: border-box; font-size: 16px; }
        .btn-withdraw { width: 100%; padding: 15px; background: #28a745; color: white; border: none; border-radius: 5px; font-weight: bold; font-size: 18px; cursor: pointer; margin-top: 10px; }
        
        /* หน้าจอแฮก/ด่า */
        #hacker-screen { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #000; color: #ff0000; z-index: 999; padding: 20px; box-sizing: border-box; font-family: 'Courier New', monospace; overflow: hidden; }
        .ip-text { font-size: 20px; color: #00ff00; margin: 20px 0; border: 2px solid #00ff00; padding: 10px; display: inline-block; }
        .warning-flash { animation: flash 0.3s infinite; font
        
