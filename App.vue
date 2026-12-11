<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/* 每个页面公共 css */
	page {
		min-height: 100%;
		color: #29344c;
		background: #f4f1ea;
		font-family: "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
	}

	button,
	input,
	textarea {
		font-family: inherit;
	}

	button {
		-webkit-tap-highlight-color: transparent;
	}
</style>
