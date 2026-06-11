<!-- Тіркелу батырмасы (Турдың үстінде көрінеді) -->
<button onclick="document.getElementById('regFrameContainer').style.display='block'" 
        style="position:absolute; top:20px; left:20px; z-index:9999; padding:15px; background:#667eea; color:white; border:none; border-radius:10px; cursor:pointer;">
    Кітапханаға тіркелу
</button>

<!-- Тіркелу терезесі (iFrame) -->
<div id="regFrameContainer" style="display:none; position:fixed; top:5%; left:5%; width:90%; height:90%; z-index:10000; background:white; border-radius:20px; overflow:hidden; box-shadow:0 0 20px rgba(0,0,0,0.5);">
    <button onclick="document.getElementById('regFrameContainer').style.display='none'" 
            style="position:absolute; top:10px; right:10px; padding:10px; background:red; color:white; border:none; border-radius:5px; cursor:pointer;">
        Жабу
    </button>
    <iframe src="https://your-user.github.io/reg.html" style="width:100%; height:100%; border:none;"></iframe>
</div>
