<!doctype html>
<html>

<head>
  <meta charset="utf-8">

  <title>Melco Resorts & Entertainment</title>

  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">

  <link rel="icon" type="image/x-icon" href="favicon.ico">

  <script>
    function getCookie(cookie) {
      return document.cookie.split(";").reduce(function (prev, c) {
        var arr = c.split("=");
        return (arr[0].trim() === cookie) ? arr[1] : prev;
      }, undefined);
    }

    if (document.cookie.includes("x-sid")) {
      window.localStorage.clear();

      window.localStorage.setItem("x-sid", getCookie("x-sid"));
      window.localStorage.setItem("station", getCookie("station"));

      if (document.cookie.includes("patronId")) {
        window.localStorage.setItem("patronId", getCookie("patronId"));

        if (document.cookie.includes("patronEnquiryTab")) {
          window.localStorage.setItem("patronEnquiryTab", getCookie("patronEnquiryTab"));
        }
      }

      if (document.cookie.includes("reportName")) {
        window.localStorage.setItem("reportName", getCookie("reportName"));
      }
    }

    if (window.location.href.includes("localhost") || window.location.href.includes("gemsv2-dev")) {
      window["app-env"] = "dev";
    } else if (window.location.href.includes("gemsv2-sit")) {
      window["app-env"] = "sit";
    } else if (window.location.href.includes("gemsv2-qa")) {
      window["app-env"] = "qa";
    } else if (window.location.href.includes("g2-qamanila")) {
      window["app-env"] = "manila-qa";
    } else if (window.location.href.includes("cyprus-dev")) {
      window["app-env"] = "cyprus-dev";
    } else if (window.location.href.includes("cyprus-qa")) {
      window["app-env"] = "cyprus-qa";
    } else if (window.location.href.includes("g2-new")) {
      window["app-env"] = "prod-new";
    } else {
      window["app-env"] = "prod";
    }

    if (window["app-env"] == "qa" || window["app-env"] == "prod" || window["app-env"] == "prod-new") {
      window["adrum-start-time"] = new Date().getTime();

      (function (config) {
        config.appKey = (window["app-env"] == "qa" ? "AD-AAB-AAF-SSE" : "AD-AAB-AAF-KZT");
        config.adrumExtUrlHttp = "http://cdn.appdynamics.com";
        config.adrumExtUrlHttps = "https://cdn.appdynamics.com";
        config.beaconUrlHttp = "http://col.eum-appdynamics.com";
        config.beaconUrlHttps = "https://col.eum-appdynamics.com";
        config.xd = {
          enable: true
        };
      })(window["adrum-config"] || (window["adrum-config"] = {}));

      if ("https:" === document.location.protocol) {
        document.write(unescape('%3Cscript') +
          // " src='https://cdn.appdynamics.com/adrum/adrum-4.3.3.5.js'" +
          " src='/assets/js/adrum.js'" +
          " type='text/javascript' charset='UTF-8'" +
          unescape('%3E%3C/script%3E'));
      } else {
        document.write(unescape('%3Cscript') +
          // " src='http://cdn.appdynamics.com/adrum/adrum-4.3.3.5.js'" +
          " src='/assets/js/adrum.js'" +
          " type='text/javascript' charset='UTF-8'" +
          unescape('%3E%3C/script%3E'));
      }
    }
  </script>
</head>

<body>
  <app-root>Loading...</app-root>
</body>

</html>
