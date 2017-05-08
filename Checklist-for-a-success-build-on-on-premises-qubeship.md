# Pre-conditions:
1. Check the environment variables in your .bash_profile/.bashrc:
    * Ensure ENV_TYPE=dev-opprem
    * Ensure some exports:

    ``` bash
    export GITHUB_BASE_URL=https://github-isl-01.ca.com/api/v3
    export API_URL_BASE=http://192.168.99.100:9080

    # get your key from http://firebase.google.com
    FIREBASE_DB_URL=https://qubeship-526e6.firebaseio.com
    FIREBASE_API_KEY=<put your firebase key here>

    # virutal env
    export WORKON_HOME=$HOME/.virtualenvs
    export VIRTUALENVWRAPPER_VIRTUALENV_ARGS='--no-site-packages'
    source $HOME/Library/Python/2.7/bin/virtualenvwrapper.sh
    export activatesrc=~/.virtualenvs/qube_base_python/bin/activate

    # ngrok: create an account at https://ngrok.com
    export NGROK_AUTH=<your ngrok key here>
    export NGROK_HOSTNAME=<your ngrok host name>

    ```

    * Ensure qube_destination function exists:
    ``` bash
    function qube_destination {
        export QUBE_API_URL=${1:-http://192.168.99.100:9080}
        export qube_env="-e QUBE_API_URL=$QUBE_API_URL"
    }
    ```
    * Ensure qube function exists:
    ``` bash
    qube_img=qubeship/cli:latest
    function qube {
        docker run --rm -it $qube_env -v $HOME:/home/qube -v $PWD:/work $qube_img qube $@;
    }
    ```

2.  Get the most recent CLI:
    `deocker pull qubeship/cli:latest`

3.  Check you have data for toolchains, opinions, endpoints.
    ``` bash
    qube toolchain list
    qube opinion list
    qube endpoints list
    ```

    If not, dump and load from production:
    ``` bash
    bootstrap/mongo_dump.sh
    bootstrap/mongo_load.sh
    ```
    
    Verify data is loaded by listing toolchains, opinions and endpoints.
    
    If you are trying to build jarvis-apis project, make sure the jarvis tool chain is available:
    ```
    qube toolchain get --toolchain-id 5909a34697b368001ead237a 
    ```
    

# Build a project (jarvis-apis):


	3. Check the project is using correct toolchain (5909a34697b368001ead237a, Qubeship-Jarvis-Toolchain)
	
	4. Removed old projects 
	5. Create project using jarvis toolchainqubex service create --import-url https://github-isl-01.ca.com/zhaji29/jarvis_apis --toolchain-id 5909a34697b368001ead237a --service-name jarvis-apis --branch prd --language java
	qubex project create  --project-name jarvis_apis  --toolchain-id 5909a34697b368001ead237a    --language java 
	
	zhaji29mac1653:jarvis_apis zhaji29$ qubex project list
	+----+--------------------------------------+----------+-------------+---------------------------+------------------------+--------------------------+--------------------------------------+----------+---------------+
	| No |                  ID                  | Language |     Name    |       Toolchain Name      | Default Container Name |       Opinion Name       |                Org Id                | App Type |  Created Date |
	+----+--------------------------------------+----------+-------------+---------------------------+------------------------+--------------------------+--------------------------------------+----------+---------------+
	| 0  | 6fd00794-6f38-447a-ad01-b2373144bf15 |   java   | jarvis_apis | Qubeship-Jarvis-Toolchain |       jarvisapis       | Qubeship default opinion | 8cb8db66-b040-3b02-902d-3fe0fa780cc1 |   api    | 1494002115329 |
	+----+--------------------------------------+----------+-------------+---------------------------+------------------------+--------------------------+--------------------------------------+----------+---------------+
	
	6. Docker-compose stop  and start
	7. Pulled bootstrap and CLI for most recent versions
	8. Fixed bear token in Jenkins: use qubeshiq master token
	9. Checked Monodb contents are right
	10. Checked github EE web hook, keep the one with correct project id
	11. Redeliver notification payloads.
	12. Checked listener: docker logs -f bootstrap_git_listener_1
	13. 
