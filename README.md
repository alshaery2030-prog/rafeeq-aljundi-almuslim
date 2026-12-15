# rafeeq-aljundi-almuslim
تطبيق رفيق الجندي المسلم، تطبيق إسلامي شامل للأذكار والقرآن الكريم والأدعية والتوجيهات الإسلامية.

<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", function () {
    navigator.serviceWorker.register("./service-worker.js")
      .then(function () {
        console.log("تم تفعيل العمل دون إنترنت");
      })
      .catch(function (error) {
        console.log("خطأ في التسجيل:", error);
      });
  });
}
</script>
