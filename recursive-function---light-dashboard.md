```code
// it checks this array => [ { "foo": [{},{},{},...] }, { "foo": [{},{},{},...] }, { "foo": [{},{},{},...] }, ... ]
function foo (r, w){
	var data = foo; // read data from ui editor
	if (data.lenght ===  r) {
		// call update function 
	} else if (data[r].widgets.length === w){
		foo(r+1, 0);
	} else {
		if(id === undefined) {
			OKpnotifyMessage(function () {
				// set random widgets id
				// update ui
				foo(r, w+1);
			});
			NOKpnotifyMessage(function () {
				return false;
			});
		}
		if(id !== undefined) {
			foo(r, w+1);
		}
	}
}
```