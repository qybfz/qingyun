/* ============================================================
   青耘帮扶站 - 全站共享脚本
   功能：导航、字体开关、计算器、反诈题库、通话弹窗、
        语音提醒、表单校验、Toast 提示
   ============================================================ */

document.addEventListener('DOMContentLoaded', function () {

  /* ===== 导航栏移动端切换 ===== */
  var navToggle = document.getElementById('navToggle');
  var navMenu = document.getElementById('navMenu');
  if (navToggle && navMenu) {
    navToggle.addEventListener('click', function () {
      navMenu.classList.toggle('open');
    });
    navMenu.querySelectorAll('a').forEach(function (a) {
      a.addEventListener('click', function () { navMenu.classList.remove('open'); });
    });
  }

  /* ===== 字体大小开关（全站持久化） ===== */
  var fontState = localStorage.getItem('qy-font') || 'normal';
  applyFont(fontState);
  document.querySelectorAll('[data-font-set]').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var size = this.getAttribute('data-font-set');
      applyFont(size);
      localStorage.setItem('qy-font', size);
      updateFontActive(size);
      showToast('已切换为' + fontLabel(size));
    });
  });
  updateFontActive(fontState);

  function applyFont(size) {
    document.documentElement.classList.remove('font-large', 'font-xlarge');
    if (size === 'large') document.documentElement.classList.add('font-large');
    if (size === 'xlarge') document.documentElement.classList.add('font-xlarge');
  }
  function fontLabel(size) {
    return size === 'large' ? '大号字体' : size === 'xlarge' ? '超大号字体' : '标准字体';
  }
  function updateFontActive(size) {
    document.querySelectorAll('[data-font-set]').forEach(function (btn) {
      btn.classList.toggle('active', btn.getAttribute('data-font-set') === size);
    });
  }

  /* ===== Toast 提示 ===== */
  window.showToast = function (msg) {
    var toast = document.getElementById('toast');
    if (!toast) {
      toast = document.createElement('div');
      toast.id = 'toast';
      toast.className = 'toast';
      document.body.appendChild(toast);
    }
    toast.textContent = msg;
    toast.classList.add('show');
    clearTimeout(window._toastTimer);
    window._toastTimer = setTimeout(function () { toast.classList.remove('show'); }, 2400);
  };

  /* ===== 通话弹窗 ===== */
  var callBtn = document.getElementById('callBtn');
  if (callBtn) {
    callBtn.addEventListener('click', function () {
      openCallModal();
    });
  }
  var voiceBtn = document.getElementById('voiceBtn');
  if (voiceBtn) {
    voiceBtn.addEventListener('click', function () {
      showToast('正在聆听…请说出"我要呼叫志愿者"');
      setTimeout(function () { openCallModal(); }, 1500);
    });
  }
  function openCallModal() {
    var overlay = document.getElementById('callModal');
    if (!overlay) return;
    overlay.classList.add('show');
    var status = document.getElementById('callStatus');
    var statusText = document.getElementById('callStatusText');
    status.className = 'call-status connecting show';
    statusText.textContent = '正在为您接通志愿者，请稍候…';
    setTimeout(function () {
      status.className = 'call-status active show';
      statusText.textContent = '已接通！大学生志愿者小李正在与您通话，时长 00:01';
    }, 2500);
  }
  var callEnd = document.getElementById('callEnd');
  if (callEnd) {
    callEnd.addEventListener('click', function () {
      var overlay = document.getElementById('callModal');
      overlay.classList.remove('show');
      document.getElementById('callStatus').className = 'call-status';
      showToast('通话已结束，感谢您的使用');
    });
  }

  /* ===== 语音提醒开关 ===== */
  document.querySelectorAll('[data-reminder]').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var item = this.closest('.reminder-item');
      var type = this.getAttribute('data-reminder');
      var isOn = item.classList.toggle('on');
      var label = this.querySelector('.ri-label');
      if (label) label.textContent = isOn ? '已开启' : '点击开启';
      if (isOn) {
        showToast('已开启' + reminderLabel(type) + '，到时将语音播报提醒');
        speak(reminderLabel(type) + '提醒已开启，我们会按时语音播报通知您');
      }
    });
  });
  function reminderLabel(type) {
    var map = { medicine: '吃药', checkup: '复诊', activity: '社区活动' };
    return map[type] || '提醒';
  }
  function speak(text) {
    if ('speechSynthesis' in window) {
      var u = new SpeechSynthesisUtterance(text);
      u.lang = 'zh-CN'; u.rate = .9;
      speechSynthesis.cancel();
      speechSynthesis.speak(u);
    }
  }

  /* ===== 计算器 ===== */
  var calcDisplay = document.getElementById('calcDisplay');
  if (calcDisplay) {
    var expr = '';
    document.querySelectorAll('[data-calc]').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var val = this.getAttribute('data-calc');
        if (val === 'C') { expr = ''; calcDisplay.textContent = '0'; return; }
        if (val === 'del') { expr = expr.slice(0, -1); calcDisplay.textContent = expr || '0'; return; }
        if (val === '=') {
          try {
            var safe = expr.replace(/×/g, '*').replace(/÷/g, '/').replace(/−/g, '-');
            if (!/^[0-9+\-*/.()% ]+$/.test(safe)) throw new Error();
            var result = Function('"use strict";return (' + safe + ')')();
            expr = String(Math.round(result * 1e8) / 1e8);
            calcDisplay.textContent = expr;
          } catch (e) {
            calcDisplay.textContent = '错误';
            expr = '';
          }
          return;
        }
        expr += val;
        calcDisplay.textContent = expr;
      });
    });
  }

  /* ===== 反诈知识题库 ===== */
  var quiz = document.getElementById('quizArea');
  if (quiz) {
    var questions = [
      { q: '陌生人打来电话，说您的医保卡异常需要转账验证，您应该？', opts: ['立即按对方说的转账', '挂断电话，拨打12333或报警核实', '把银行卡号告诉对方'], a: 1, ex: '正确！公检法、医保部门绝不会电话要求您转账，一律是诈骗。' },
      { q: '有人向您推荐"高收益、零风险、保本保息"的理财产品，您应该？', opts: ['赶紧把养老钱全投进去', '天上不会掉馅饼，高收益必伴高风险，坚决拒绝', '先投一点试试看'], a: 1, ex: '正确！凡是承诺"零风险高收益"的，都是诈骗陷阱。' },
      { q: '收到短信说中奖了，需要先交"手续费"才能领奖，您应该？', opts: ['交手续费领大奖', '这是典型的先交钱后兑奖骗局，直接删除并拉黑', '把手续费讨价还价'], a: 1, ex: '正确！正规中奖不会让您先交钱，先交钱的都是骗局。' },
      { q: '有"熟人"通过微信让您紧急转账，您应该？', opts: ['马上转账', '打电话或视频向本人当面核实，确认是本人再转', '半信半疑也先转了'], a: 1, ex: '正确！转账前务必电话或视频核实身份，谨防冒充熟人诈骗。' },
      { q: '有人上门推销号称能"治百病"的保健品，您应该？', opts: ['花大价钱购买', '不轻信、不购买，必要时请子女或社区帮忙辨别', '买来送给老伴'], a: 1, ex: '正确！保健品不能治病，"治百病"都是虚假宣传。' }
    ];
    var cur = 0, score = 0, answered = false;
    var qText = document.getElementById('quizQuestion');
    var qOpts = document.getElementById('quizOptions');
    var qProgress = document.getElementById('quizProgress');
    var qBar = document.getElementById('quizBar');
    var qFeedback = document.getElementById('quizFeedback');

    function renderQuiz() {
      if (cur >= questions.length) { showResult(); return; }
      answered = false;
      qFeedback.className = 'quiz-feedback';
      var item = questions[cur];
      qText.textContent = (cur + 1) + '. ' + item.q;
      qProgress.textContent = '第 ' + (cur + 1) + ' / ' + questions.length + ' 题';
      qBar.style.width = ((cur / questions.length) * 100) + '%';
      qOpts.innerHTML = '';
      item.opts.forEach(function (o, i) {
        var b = document.createElement('button');
        b.className = 'quiz-option';
        b.textContent = o;
        b.addEventListener('click', function () {
          if (answered) return;
          answered = true;
          if (i === item.a) {
            b.classList.add('correct'); score++;
            qFeedback.textContent = item.ex; qFeedback.className = 'quiz-feedback ok show';
          } else {
            b.classList.add('wrong');
            qOpts.children[item.a].classList.add('correct');
            qFeedback.textContent = '正确答案是：' + item.opts[item.a] + '。' + item.ex;
            qFeedback.className = 'quiz-feedback no show';
          }
          qBar.style.width = (((cur + 1) / questions.length) * 100) + '%';
          setTimeout(function () {
            cur++; renderQuiz();
          }, 2000);
        });
        qOpts.appendChild(b);
      });
    }
    function showResult() {
      qProgress.textContent = '答题完成';
      qBar.style.width = '100%';
      qOpts.innerHTML = '';
      qFeedback.className = 'quiz-feedback';
      var pct = Math.round((score / questions.length) * 100);
      var msg = pct >= 80 ? '防骗意识很强，继续保持！' : pct >= 60 ? '有一定防骗意识，还需加强学习。' : '建议多关注反诈科普，提升防范意识。';
      qText.innerHTML = '<div class="quiz-result"><div class="score">' + score + '/' + questions.length + ' 分</div><div class="score-label">' + msg + '</div><button class="btn btn-primary" id="quizRestart" style="margin-top:16px">重新答题</button></div>';
      document.getElementById('quizRestart').addEventListener('click', function () { cur = 0; score = 0; renderQuiz(); });
    }
    renderQuiz();
  }

  /* ===== 报名表单 ===== */
  var signupForm = document.getElementById('signupForm');
  if (signupForm) {
    signupForm.addEventListener('submit', function (e) {
      e.preventDefault();
      var name = this.querySelector('[name=name]').value.trim();
      var phone = this.querySelector('[name=phone]').value.trim();
      var ok = true;
      var nameErr = document.getElementById('nameErr');
      var phoneErr = document.getElementById('phoneErr');
      nameErr.classList.remove('show'); phoneErr.classList.remove('show');
      if (!name) { nameErr.classList.add('show'); ok = false; }
      if (!/^1[3-9]\d{9}$/.test(phone)) { phoneErr.classList.add('show'); ok = false; }
      if (ok) {
        var success = document.getElementById('signupSuccess');
        success.classList.add('show');
        this.reset();
        showToast('报名提交成功！我们会尽快与您联系。');
        setTimeout(function () { success.classList.remove('show'); }, 5000);
      }
    });
  }

  /* ===== 联系反馈表单 ===== */
  var contactForm = document.getElementById('contactForm');
  if (contactForm) {
    contactForm.addEventListener('submit', function (e) {
      e.preventDefault();
      var phone = this.querySelector('[name=cphone]').value.trim();
      var content = this.querySelector('[name=ccontent]').value.trim();
      toggleErr('cphoneErr', !/^1[3-9]\d{9}$/.test(phone));
      toggleErr('ccontentErr', !content);
      if (/^1[3-9]\d{9}$/.test(phone) && content) {
        var success = document.getElementById('contactSuccess');
        success.classList.add('show');
        this.reset();
        showToast('反馈已提交，感谢您的宝贵意见！');
        setTimeout(function () { success.classList.remove('show'); }, 5000);
      }
    });
  }
  function toggleErr(id, show) {
    var el = document.getElementById(id);
    if (el) el.classList.toggle('show', show);
  }

  /* ===== 定位组件 - 获取附近社区（前端原型模拟） ===== */
  var locBtn = document.getElementById('locBtn');
  if (locBtn) {
    locBtn.addEventListener('click', function () {
      var status = document.getElementById('locStatus');
      var result = document.getElementById('locResult');
      status.textContent = '正在获取您的位置…';
      result.innerHTML = '';
      locBtn.disabled = true;
      locBtn.style.opacity = '.6';

      // 尝试使用浏览器地理定位，失败则使用模拟数据
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
          function (pos) {
            showNearbyCommunities(status, result, pos.coords.latitude, pos.coords.longitude);
            locBtn.disabled = false; locBtn.style.opacity = '1';
          },
          function () {
            // 定位失败/拒绝，使用模拟数据
            showNearbyCommunities(status, result, null, null);
            locBtn.disabled = false; locBtn.style.opacity = '1';
          },
          { timeout: 5000 }
        );
      } else {
        showNearbyCommunities(status, result, null, null);
        locBtn.disabled = false; locBtn.style.opacity = '1';
      }
    });
  }
  function showNearbyCommunities(statusEl, resultEl, lat, lng) {
    var hasLoc = lat !== null;
    statusEl.textContent = hasLoc
      ? '已获取您的位置（纬度 ' + lat.toFixed(4) + '，经度 ' + lng.toFixed(4) + '），为您找到以下附近社区服务点：'
      : '已为您模拟定位，以下为附近社区服务点：';
    var communities = [
      { name: '阳光社区服务中心', dist: '0.8km', addr: '临江街道阳光社区' },
      { name: '幸福里社区服务站', dist: '1.2km', addr: '浪头镇幸福里小区' },
      { name: '振安区老年活动中心', dist: '1.5km', addr: '振安区珍珠街道' },
      { name: '丹东新区社区服务点', dist: '2.0km', addr: '丹东新区科技路' }
    ];
    var html = '<div class="loc-comm-list">';
    communities.forEach(function (c) {
      html += '<div class="loc-comm-item">' +
        '<div class="loc-comm-info"><div class="loc-comm-name">' + c.name + '</div>' +
        '<div class="loc-comm-addr">' + c.addr + '</div></div>' +
        '<span class="loc-comm-dist">' + c.dist + '</span></div>';
    });
    html += '</div>';
    resultEl.innerHTML = html;
  }

  /* ===== 平滑滚动锚点高亮 ===== */
  var navLinks = document.querySelectorAll('.nav-menu a');
  if (navLinks.length && document.body.getAttribute('data-page')) {
    var page = document.body.getAttribute('data-page');
    navLinks.forEach(function (a) {
      if (a.getAttribute('data-page') === page) a.classList.add('active');
    });
  }

});
