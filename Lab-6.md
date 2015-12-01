Add lifecycle functions to SelectedLunchPanel and LunchOptionsPanel; insert a console.log


    componentWillMount() {
        console.log('will mount');
    }

    componentDidMount(e) {
        console.log('did mount');
    }

    componentWillReceiveProps(nextProps) {
        console.log('will receive Props', nextProps);
    }

    componentWillUpdate(nextProps, nextState) {
        console.log('will update', nextProps, nextState);
    }

    componentDidUpdate(nextProps, nextState) {
        console.log('did update', nextProps, nextState);
    }

    componentWillUnmount() {
        console.log('will unmount', nextProps, nextState);
    }