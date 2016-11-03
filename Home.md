# Welcome to the Projects wiki!
## The current project is to make a 3-D sphere with [three.js](https://threejs.org/) which is javascript code used to accomplish the forementioned task...
My current code consists of this...	

            `<script src="three.js-master\three.js-master\build\three.min.js"></script>`
		    `<script>
			    var scene = new THREE.Scene();
			    scene.background= new THREE.Color( 0x000066 );
			    var camera = new THREE.PerspectiveCamera( 75, window.innerWidth/window.innerHeight, 0.1, 1000 );

			    var renderer = new THREE.WebGLRenderer();
			    renderer.setSize( window.innerWidth, window.innerHeight );

			    document.body.appendChild( renderer.domElement );
			
			    var geometry1 = new THREE.ConeGeometry( 1, 3, 6 );
                            var material1 = new THREE.MeshBasicMaterial( {color: 0xffff00} );
                            var cone = new THREE.Mesh( geometry1, material1 );
                            scene.add( cone );			

			    var geometry = new THREE.SphereGeometry( 5, 32, 32 );
			    var material = new THREE.MeshBasicMaterial( {color: 0x00ffff, wireframe: true} );
			    var sphere = new THREE.Mesh( geometry, material );
			    scene.add( sphere );

			    camera.position.z = 5;

			    var render = function () {
				    requestAnimationFrame( render );

				    sphere.rotation.x += 0.01;
				    sphere.rotation.y += 0.01;
				    cone.rotation.x += 0.01;
				    cone.rotation.y += 0.01;
				    renderer.render(scene, camera);
			    };
			
			    render();
		    </script>`