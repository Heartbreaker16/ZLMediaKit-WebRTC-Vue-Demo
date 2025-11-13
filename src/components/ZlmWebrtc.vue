<script setup lang="ts">
import { ZLMRTCClient } from '../../public/js/ZLMRTCClient.js'
import { ref } from "vue";

let player = null;
let receiveOnly = true;

const isHttps = 'https:' === document.location.protocol;
const isLocal = ['localhost', '127.0.0.1'].includes(window.location.host.split(':')[0]) ||
  "file:" === document.location.protocol;

const type = ref('play');

const apiHost = isLocal ? "http://127.0.0.1" : `${document.location.protocol}//${window.location.host}`;

receiveOnly = type.value === 'play';

if (!isHttps && !isLocal) {
  alert('本demo需要在https的网站访问, 如果你要推流的话(this demo must access in site of https if you want to push stream)');
}

const streamUrl = ref();
const initStreamUrl = () => {
  const href = window.location.href;
  const newURL = new URL(href)
  const searchParams = newURL.searchParams;
  let _type = searchParams.get('type');
  if (!['echo','push','play'].includes(_type)) {
    _type = 'play';
  }
  let _app = searchParams.get('app');
  if (!['live'].includes(_app)) {
    _app = 'live';
  }
  let _stream = searchParams.get('stream');
  if (!['test'].includes(_stream)) {
    _stream = 'test';
  }
  searchParams.set('type', _type);
  searchParams.set('app', _app);
  searchParams.set('stream', _stream);
  type.value = _type;
  streamUrl.value = apiHost + `/index/api/webrtc?app=${_app}&stream=${_stream}&type=${_type}`
}

initStreamUrl()

const onTypeClick = (t: 'play' | 'push' | 'echo') => {
  const url = new URL(streamUrl.value);
  url.searchParams.set("type", t);
  receiveOnly = 'play' === t;
  type.value = t;
  streamUrl.value = url.toString();
}

const video = ref(null);
const selfVideo = ref(null);

const resolution = ref();
const resolutions = ref([]);

const videoDevice = ref();
const videoDevices = ref([]);

const audioDevice = ref();
const audioDevices = ref([]);

const simulcast = ref(false);
const useCamera = ref(true);
const audioEnable = ref(true);
const videoEnable = ref(true);

const datachannel = ref(null);
const messageReceive = ref(null);
const messageSend = ref(null);
const aliveStreamList = ref([]);
const switchDevice = ref(true);

// console.log(ZLMRTCClient)
ZLMRTCClient.GetAllScanResolution().forEach((r, i) => {
  const text = `${r.label}(${r.width}x${r.height})`;
  const selected = 1080*720 <= r.width * r.height && r.width * r.height <= 1280*720;
  if (selected) {
    resolution.value = r;
  }
  const option = {
    value: r,
    text,
    selected,
  }
  resolutions.value.push(option);
});

const changeResolution = (e) => {
  resolution.value = resolutions.value[e.target.selectedIndex].value;
};

ZLMRTCClient.GetAllMediaDevice().then(devices => {
  devices.forEach(device => {
    const option = {
      value: device,
      text: device.label + ":" + device.deviceId,
    }
    if (device.kind == 'videoinput') {
      videoDevices.value.push(option);
    } else if (device.kind == 'audioinput') {
      audioDevices.value.push(option);
    } else if (device.kind == 'audiooutput') {
      // useless
      //console.error('not support device')
    }
  })
}).catch(e => {
  console.error(e);
})

const changeVideoDevice = (e) => {
  videoDevice.value = videoDevices.value[e.target.selectedIndex].value;
};

const changeAudioDevice = (e) => {
  audioDevice.value = audioDevices.value[e.target.selectedIndex].value;
};

const startPlay = () => {
  let res = resolution.value;
  let h = parseInt(res.height);
  let w = parseInt(res.width);

  const url = new URL(streamUrl.value);
  const newUrl = new URL(window.location.href);
  let count = 0;
  if (url.searchParams.has('app')) {
    newUrl.searchParams.set('app', url.searchParams.get('app'));
    count++;
  }
  if (url.searchParams.has('stream')) {
    newUrl.searchParams.set('stream', url.searchParams.get('stream'));
    count++;
  }
  if (url.searchParams.has('type')) {
    newUrl.searchParams.set('type', url.searchParams.get('type'));
    count++;
  }
  if (count > 0) {
    window.history.pushState(null, null, newUrl);
  }

  let videoDeviceId = ''
  let audioDeviceId = ''

  if (!receiveOnly) {
    videoDeviceId = videoDevice.value?.deviceId || ''
    audioDeviceId = audioDevice.value?.deviceId || ''
  }

  player = new ZLMRTCClient.Endpoint({
        element: video.value,// video 标签
        debug: true,// 是否打印日志
        zlmsdpUrl: streamUrl.value,//流地址
        simulcast: simulcast.value,
        useCamera: useCamera.value,
        audioEnable: audioEnable.value,
        videoEnable: videoEnable.value,
        recvOnly: receiveOnly,
        resolution: { w, h },
        usedatachannel: datachannel.value.checked,
        videoId: videoDeviceId, // 不填选择默认的
        audioId: audioDeviceId, // 不填选择默认的
      }
  );

  player.on(ZLMRTCClient.Events.WEBRTC_ICE_CANDIDATE_ERROR, (e) => {
    // ICE 协商出错
    console.error('ICE 协商出错', e);
  });

  player.on(ZLMRTCClient.Events.WEBRTC_ON_REMOTE_STREAMS, (s) => {
    //获取到了远端流，可以播放,如果element 为null 或者不传,可以在这里播放(如下注释代码)
    /*
      document.getElementById('video').srcObject=s;
    */
    console.log('播放成功',s);
  });

  player.on(ZLMRTCClient.Events.WEBRTC_OFFER_ANWSER_EXCHANGE_FAILED, (e) => {
    // offer anwser 交换失败
    console.log('offer anwser 交换失败',e);
    stop();
  });

  player.on(ZLMRTCClient.Events.WEBRTC_ON_LOCAL_STREAM, (s) =>{
    // 获取到了本地流
    selfVideo.value.srcObject = s;
    selfVideo.value.muted = true;
    //console.log('offer anwser 交换失败',e)
  });

  player.on(ZLMRTCClient.Events.CAPTURE_STREAM_FAILED, (e) => {
    // 获取本地流失败
    console.log('获取本地流失败');
  });

  player.on(ZLMRTCClient.Events.WEBRTC_ON_CONNECTION_STATE_CHANGE, (state) => {
    // RTC 状态变化 ,详情参考 https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/connectionState
    console.log('当前状态==>',state);
  });

  player.on(ZLMRTCClient.Events.WEBRTC_ON_DATA_CHANNEL_OPEN, (event) => {
    console.log('rtc datachannel 打开 :', event);
  });

  player.on(ZLMRTCClient.Events.WEBRTC_ON_DATA_CHANNEL_MSG, (event) => {
    console.log('rtc datachannel 消息 :', event.data);
    messageReceive.value.value = event.data;
  });
  player.on(ZLMRTCClient.Events.WEBRTC_ON_DATA_CHANNEL_ERR, (event) => {
    console.log('rtc datachannel 错误 :', event);
  });
  player.on(ZLMRTCClient.Events.WEBRTC_ON_DATA_CHANNEL_CLOSE, (event) => {
    console.log('rtc datachannel 关闭 :',event);
  });
}

const start = () => {
  stop();
  let res = resolution.value;
  let h = parseInt(res.height);
  let w = parseInt(res.width);

  if (useCamera.value && !receiveOnly) {
    ZLMRTCClient.isSupportResolution(w, h).then(e => {
      startPlay();
    }).catch(e => {
      alert("not support resolution");
    });
  } else {
    startPlay();
  }
}

const stop = () => {
  if (player) {
    player.close();
    player = null;
    const remote = video.value;
    if (remote) {
      remote.srcObject = null;
      remote.load();
    }
    const local = selfVideo.value;
    local.srcObject = null;
    local.load();
  }
}

const send = () => {
  if (player) {
    //send msg reference https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel/send
    player.sendMsg(messageSend.value.value);
  }
}

const close = () => {
  if (player) {
    player.closeDataChannel();
  }
}

const onClickToPlay = (app, stream) => {
  console.log(`onClickToPlay: ${app}/${stream}`);
  streamUrl.value = `${apiHost}/index/api/webrtc?app=${app}&stream=${stream}&type=play`;
  start();
}

const clearStreamList = () => {
  aliveStreamList.value = []
}

const fillStreamList = (json: string) => {
  clearStreamList();
  if (json.code != 0 || !json.data) {
    return;
  }
  let ss = {};
  for (let o of json.data) {
    if (ss[o.app]) {
      ss[o.app].add(o.stream);
    } else {
      let set = new Set();
      set.add(o.stream);
      ss[o.app] = set;
    }
  }

  for (let app in ss) {
    for (let stream of ss[app]) {
      if (stream) {
        aliveStreamList.value.push({ app, stream });
      }
    }
  }
}

const getData = async (url) => {
  const response = await fetch(url, {
    method: 'GET'
  });
  const data = await response.json();
  //console.log(data);
  return data;
}

const getMediaList = () => {
  let url = apiHost + "/index/api/getMediaList?secret=0VR3J4FmY9Jqelje1vAzmJLfLiiAXzO9";
  // let url = document.location.protocol + "//" + window.location.host + "/index/api/getMediaList?secret=035c73f7-bb6b-4889-a715-d9eb2d1925cc";
  let json = getData(url);
  json.then((json) => fillStreamList(json));
}

setInterval(() => {
  getMediaList();
}, 5000);

const switchVideo = () => {
  if (player) {
    // first arg bool false mean switch to screen video , second ignore
    // true mean switch to video , second is camera deviceid
    let videoDeviceId = videoDevice.value?.deviceId
    player.switchVideo(switchDevice.value, videoDeviceId).then(() => {
      // switch video successful
    }).catch(e => {
      // switch video failed
      console.error(e);
    })
  }
}

const switchAudio = () => {
  if (player) {
    // first arg bool false mean switch to screen audio , second ignore
    // true mean switch to mic , second is mic deviceid
    let audioDeviceId = audioDevice.value?.deviceId
    player.switcAudio(switchDevice.value, audioDeviceId).then(() => {
      // switch audio successful
    }).catch(e => {
      // switch audio failed
      console.error(e);
    })
  }
}
</script>

<template>
  <div style="text-align: center;">
    <div>
      <video ref='video' controls autoplay>
        Your browser is too old which doesn't support HTML5 video.
      </video>

      <video ref='selfVideo' controls autoplay>
        Your browser is too old which doesn't support HTML5 video.
      </video>
    </div>

    <div style="float: left; width:30%;">
      <div>已存在的流列表，点击自动播放:</div>
      <div>每5秒自动刷新</div>
      <ol id="aliveStreamList">
        <li v-for="item in aliveStreamList" @click="onClickToPlay(item.app, item.stream)">{{item.app}}/{{item.stream}}</li>
      </ol>
    </div>

    <div style="float: right; width: 70%">
      <p>
        <label>
          url: <input type="text" style="width:70%" ref='streamUrlInput' v-model="streamUrl">
        </label>
      </p>
      <p>
        <label>
          simulcast: <input type="checkbox" v-model='simulcast'>
        </label>
      </p>
      <p>
        <label>
          useCamera: <input type="checkbox" v-model='useCamera'>
        </label>
      </p>
      <p>
        <label>
          audioEnable: <input type="checkbox" v-model='audioEnable'>
        </label>
      </p>
      <p>
        <label>
          videoEnable: <input type="checkbox" v-model='videoEnable'>
        </label>
      </p>
      <p>
        <label>
          method(play or push or echo):
          <template v-for="item in ['echo', 'push', 'play']">
            <input type="radio" :value="item" :checked="item === type" @click="onTypeClick(item)">{{item}}
          </template>
        </label>
      </p>
      <p>
        <label>
          resolution:
          <select @change="changeResolution">
            <option v-for="item in resolutions">
              {{ item.text }}
            </option>
          </select>
        </label>
      </p>
      <p>
        <label>
          datachannel: <input ref='datachannel' name="datachannel" type="checkbox" value="0">
        </label>
      </p>
      <button @click="start()">开始(start)</button>
      <button @click="stop()">停止(stop)</button>
      <p>
        <label>
          messageSend: <input type="text" ref='messageSend' value="hello word !">
        </label>
      </p>
      <p>
        <label>
          messageReceive: <input type="text" ref='messageReceive' disabled>
        </label>
      </p>
      <button @click="send()">发送(send by datachannel)</button>
      <button @click="close()">关闭(close datachannel)</button>

      <p>
        <label>
          videodevice:
          <select @change="changeVideoDevice">
            <option v-for="item in videoDevices">
              {{ item.text }}
            </option>
          </select>
        </label>
      </p>

      <p>
        <label>
          audiodevice:
          <select @change="changeAudioDevice">
            <option v-for="item in audioDevices">
              {{ item.text }}
            </option>
          </select>
        </label>
      </p>

      <p>
        <label>
          switchDevice: <input type="checkbox" v-model='switchDevice'>
        </label>
      </p>
      <button @click="switchVideo()">切换视频(switch video)</button>
      <button @click="switchAudio()">切换音频(switch audio)</button>
    </div>
  </div>
</template>

<style scoped>
video {
  width: 40vw;
  max-height: 50vh;
  height: 22.5vw; /* 默认和宽:高为 16:9 */
  object-fit: contain;
  background-color: grey;
}
#aliveStreamList > li:hover {
  color: #0000FF;
  transform: scale(1.05);
}
</style>