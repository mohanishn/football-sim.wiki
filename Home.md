<pre>
<html>
<style>
    #all {
        width: 100%;
        height: 80%;
        position: relative;
    }
    
    #field {
        border-style: solid;
        width: 80%;
        height: 80%;
        position: relative;
        float: left;
    }
    
    #box-left {
        border-style: solid;
        width: 13%;
        height: 50%;
        position: absolute;
        top: 25%;
        border-left: transparent;
        left: 0px;
    }
    
    #box-right {
        border-style: solid;
        width: 13%;
        height: 50%;
        position: absolute;
        top: 25%;
        border-right: transparent;
        left: 87%;
    }
    
    #legend {
        position: relative;
        margin-left: 10%;
        height: 80%;
        width: 2%;
        float: left;
    }
    
    #time {
        position: absolute;
        background: black;
        height: 100%;
        width: 25%;
    }
    
    #timepos {
        position: absolute;
        left: 500%;
        font-size: 60%;
    }
    
    #pos {
        position: absolute;
        background: black;
        width: 500%;
        height: 1%;
        top: 0%;
        left: -200%;
    }
	
    #maxTimeDiv {
	position: absolute;
	width: 100%;
	top: 100%;
	height: 5%;
	margin-top: 20%;
	left: -30%;
    }
    
    #buttons {
        position: relative;
        left: 40%;
    }
</style>

<body>
    <div id="all">
        <div id="field">
            <div id="box-left"></div>
            <div id="box-right"></div>
        </div>
        <div id="legend">
            <div id="time" onclick="setTime(event);">
                <div id="timepos"></div>
                <div id="pos"></div>
            </div>
	    <div id="maxTimeDiv">
	    	<input type="text" id="maxTime" onchange="setMaxTime();" style="width:150%; height:80%; float: left; font-size:11px"/>
	    </div>
        </div>
    </div>
    <div id="buttons">
        <input id="load" type="file" style="display:none;" />
        <button type="button" onclick="document.getElementById('load').click(); myLoad();">Load</button>
        <button type="button" onclick="mySave();">Save</button>
        <button type="button" onClick="myStart();">Start</button>
	<button type="button" onClick="fixPosition();">Fix Player Position</button>
	<div>
		<input id="newplayer" type="text"/>
		<button type="button" onclick="newPlayerBlue();">New Blue</button>
		<button type="button" onclick="newPlayerYello();">New Yellow</button>
	</div>
    </div>
    <script>
        var data = {
            0: {
                t1p1: {
                    x: 50,
                    y: 50,
                    state: "active",
                    team: 0,
                    name: "t1p1",
                    color: "yellow"
                },
                t1p2: {
                    x: 10,
                    y: 20,
                    state: "active",
                    team: 0,
                    name: "t1p2",
                    color: "yellow"
                }
            },
            500: {
                t1p1: {
                    x: 60,
                    y: 50,
                    state: "active",
                    team: 0,
                    name: "t1p1",
                    color: "yellow"
                },
                t1p2: {
                    x: 40,
                    y: 20,
                    state: "active",
                    team: 0,
                    name: "t1p2",
                    color: "yellow"
                }
            },
            1000: {
                t1p1: {
                    x: 65,
                    y: 50,
                    state: "active",
                    team: 0,
                    name: "t1p1",
                    color: "blue"
                },
                t1p2: {
                    x: 40,
                    y: 30,
                    state: "active",
                    team: 0,
                    name: "t1p2",
                    color: "yellow"
                }
            },
            2000: {
                t1p1: {
                    x: 75,
                    y: 55,
                    state: "active",
                    team: 0,
                    name: "t1p1",
                    color: "yellow"
                },
                t1p2: {
                    x: 40,
                    y: 30,
                    state: "active",
                    team: 0,
                    name: "t1p2",
                    color: "yellow"
                }
            }
        };

        var originalField = document.getElementById("field");

        function draw(data, time) {
            var timeData = data[time];
            var fieldObject = originalField.cloneNode(true);
            for (var id in timeData) {
                var player = timeData[id];
                var playerDiv = document.createElement("div"); // TOOD: or get element if it exists for this id.
                var playerName = document.createTextNode(player["name"]);

                var playerObject = document.createElement("div");
                playerObject.style.width = "12px";
                playerObject.style.height = "12px";
                playerObject.style.borderRadius = "50%";
                playerObject.style.borderStyle = "solid";
                playerObject.style.borderColor = "black";
                playerObject.style.background = player["color"];

		playerDiv.id = player["name"];
		playerDiv.onmousedown = capturePlayer;
                playerDiv.style.position = "absolute";
                playerDiv.style.top = (player["x"] + "%");
                playerDiv.style.left = (player["y"] + "%");

                playerDiv.appendChild(playerObject);
                playerDiv.appendChild(playerName);
                fieldObject.appendChild(playerDiv);
            }
	    fieldObject.addEventListener('mousedown', fieldMouseDown, true);
            document.getElementById("all").replaceChild(fieldObject, document.getElementById("field"));

            document.getElementById("timepos").style.top = ((time / dataTimestamps[dataTimestamps.length - 1]) * 100 - 1.0) + "%";
            document.getElementById("timepos").innerHTML = time + "(ms)";
            document.getElementById("pos").style.top = (time / dataTimestamps[dataTimestamps.length - 1]) * 100 + "%";
	
	    console.log("draw " + time + " " + JSON.stringify(data[time]));
        }

        var executing = 0;
        var start = 0;
        var dataTimestamps = Object.keys(data).sort(function(a, b) {
            return a - b;
        });
        var lastTimestamp = 0;
        var previousDataTimestamp = 0;

	function startNow() {
		document.getElementById("maxTime").value = dataTimestamps[dataTimestamps.length-1];
		originalField.addEventListener('mousedown', fieldMouseDown, true);
		console.log("done setting event");				
		draw(data, 0);
	}

        function myFrame(timestamp) {
            if (executing == 0) {
                return;
            }

            var currentDataTimestamp = dataTimestamps[start];
            //console.log(timestamp + "," + lastTimestamp + "," + currentDataTimestamp + "," + previousDataTimestamp);
            if (lastTimestamp == 0 || timestamp - lastTimestamp >= (currentDataTimestamp - previousDataTimestamp)) {
                draw(data, currentDataTimestamp);
                lastTimestamp = timestamp;
                previousDataTimestamp = currentDataTimestamp;
                start++;
            }

            if (start < dataTimestamps.length) {
                window.requestAnimationFrame(myFrame);
            } else {
		start = dataTimestamps.length - 1;
                lastTimestamp = 0;
                previousDataTimestamp = 0;
                executing = 0;
            }
        }

        function myStart() {
            executing = 1;
	    if (start == dataTimestamps.length - 1) {
		start = 0;
	    }
	    capturedPlayer = null;
            window.requestAnimationFrame(myFrame);
        }

        function mySave() {
            var json = JSON.stringify(data, undefined, 2);
            var link = document.createElement("a");
            link.download = "data.json";
            link.href = "data:text/plain;charset=utf-8," + json;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        function myLoad() {
            var files = document.getElementById("load").files;
            var f = new FileReader();
            f.onload = function(event) {
                console.info("invoked");
                var jsonText = event.target.result;
                data = JSON.parse(jsonText);
                console.info(jsonText);
            };
            f.onerror = function() {
                alert("error loading file: " + files[0]);
            }
            f.readAsText(files[0]);
        }

        function setTime(event) {
            executing = 0;
            lastTimestamp = 0;
            previousDataTimestamp = 0;

            var pos = document.getElementById("time").getBoundingClientRect();
            var timePos = event.clientY;
            var timeValue = (timePos - pos.top) / (pos.bottom - pos.top) * dataTimestamps[dataTimestamps.length - 1];
            for (var i = 0; i < dataTimestamps.length; i++) {
                if (dataTimestamps[i] >= timeValue) {
                    if ((timeValue - dataTimestamps[i - 1]) < (dataTimestamps[i] - timeValue)) {
                        start = i - 1;
                    } else {
                        start = i;
                    }
                    break;
                }
                start = i;
            }
	    draw(data, dataTimestamps[start]);
        }

        function setMaxTime() {
            var maxTime = document.getElementById("maxTime").value;
            if (maxTime > dataTimestamps[dataTimestamps.length - 1]) {
                data[maxTime] = JSON.parse(JSON.stringify(data[dataTimestamps[dataTimestamps.length - 1]]));
                delete data[dataTimestamps[dataTimestamps.length - 1]];
                dataTimestamps = Object.keys(data).sort(function(a, b) {
                    return a - b;
                });
            } else {
                var newData = {};
                for (var i = 0; i < dataTimestamps.length; i++) {
                    var newTime = maxTime / dataTimestamps[dataTimestamps.length-1] * dataTimestamps[i];
                    newData[newTime] = data[dataTimestamps[i]];
                }
                data = newData;
                dataTimestamps = Object.keys(data).sort(function(a, b) {
                    return a - b;
                });
            }
        }

	var fieldBounds = originalField.getBoundingClientRect();
	var capturedPlayer = null;
	// TODO: make sure capturedPlayer is set to null if playback is going on.
	function capturePlayer(event) {
		console.log("capturePlayer called: " + capturedPlayer);
		if (capturedPlayer == null) {
			capturedPlayer = event.currentTarget;
			capturedPlayer.childNodes[0].style.background = "pink";
			console.log("Capture: " + event.clientX + ":" + event.clientY + " " + event.currentTarget.getAttribute("id"));
		} else {
			var currentPlayerData = data[dataTimestamps[start]][capturedPlayer.getAttribute("id")];
			capturedPlayer.childNodes[0].style.background = currentPlayerData["color"];
			capturedPlayer = null;
			console.log(JSON.stringify(data));
		}
	}

	function fieldMouseDown(event) {
		console.log("mouseFieldDown: " + event.clientX + " " + event.clientY + " " + event.currentTarget.getAttribute("id"));
		if (capturedPlayer != null) {
			console.log("\t" + capturedPlayer.getAttribute("id"));
			var newTop = (event.clientY - fieldBounds.top - 10)*100/(fieldBounds.bottom - fieldBounds.top);
			var newLeft = (event.clientX - fieldBounds.left - 10)*100/(fieldBounds.right - fieldBounds.left);
			capturedPlayer.style.top = newTop + "%";
			capturedPlayer.style.left = newLeft + "%";

			var currentPlayerData = data[dataTimestamps[start]][capturedPlayer.getAttribute("id")];
			console.log(JSON.stringify(currentPlayerData) + " => " + newLeft + "," + newTop);
			currentPlayerData["x"] = newTop;
			currentPlayerData["y"] = newLeft;
		}
	}

	function fixPosition() {
		if (capturedPlayer != null) {	
			// TODO: fix current player position for rest of the timeline
		}
	}

	function newPlayerYello() {
		newPlayer("yellow");
	}
	function newPlayerBlue() {
		newPlayer("blue");
	}
	function newPlayer(team) {
		var name = document.getElementById("newplayer").value;
		var time = start;
		//console.log("Called newPlayer " + name + " " + team + " " + time + " " + dataTimestamps[time] + "," + JSON.stringify(data));
		data[dataTimestamps[time]][name] = {
                    x: 110,
                    y: 10,
                    state: "active",
                    team: 0,
                    name: name,
                    color: team
                };		;				
		draw(data, dataTimestamps[time]);
		capturedPlayer = document.getElementById(name);
		capturedPlayer.childNodes[0].style.background = "pink";
	}
	startNow();
    </script>
</body>

</html>
</pre>